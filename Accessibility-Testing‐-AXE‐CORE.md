# Accessibility Testing with axe-core: Example Test Scripts

Here are several examples of test scripts that integrate accessibility testing using axe-core, a popular accessibility engine for automated testing.

## 1. Basic JavaScript Example with axe-core

```javascript
const axe = require('axe-core');
const { JSDOM } = require('jsdom');

async function runAccessibilityCheck(html) {
  const dom = new JSDOM(html);
  const window = dom.window;
  const document = window.document;
  
  // Inject axe-core into the page
  await new Promise(resolve => {
    const script = document.createElement('script');
    script.textContent = axe.source;
    document.body.appendChild(script);
    script.onload = resolve;
  });

  // Run accessibility tests
  const results = await window.axe.run(document);
  
  // Output violations
  if (results.violations.length > 0) {
    console.error('Accessibility violations found:');
    results.violations.forEach(violation => {
      console.log(`- ${violation.description}`);
      console.log(`  Help: ${violation.help}`);
      console.log(`  Impact: ${violation.impact}`);
      console.log(`  Affected elements: ${violation.nodes.length}`);
    });
    throw new Error(`${results.violations.length} accessibility violations found`);
  }
  
  console.log('No accessibility violations found!');
}

// Example usage
const testHtml = `
  <!DOCTYPE html>
  <html>
  <head><title>Test Page</title></head>
  <body>
    <div><img src="logo.png"></div>
    <button>Click me</button>
  </body>
  </html>
`;

runAccessibilityCheck(testHtml).catch(console.error);
```

## 2. Integration with Selenium WebDriver

```javascript
const { Builder, By } = require('selenium-webdriver');
const axeBuilder = require('axe-webdriverjs');
const assert = require('assert');

(async function testAccessibility() {
  let driver;
  
  try {
    // Initialize WebDriver
    driver = await new Builder().forBrowser('chrome').build();
    
    // Navigate to your application
    await driver.get('https://your-website.com');
    
    // Inject and run axe-core
    const results = await axeBuilder(driver).analyze();
    
    // Output results
    if (results.violations.length > 0) {
      console.error('Accessibility violations found:');
      results.violations.forEach(violation => {
        console.groupCollapsed(`[${violation.impact}] ${violation.id}: ${violation.help}`);
        console.log(`Description: ${violation.description}`);
        console.log(`Help URL: ${violation.helpUrl}`);
        console.log('Affected elements:');
        violation.nodes.forEach(node => {
          console.log(`- ${node.html}`);
        });
        console.groupEnd();
      });
    }
    
    // Assert no violations
    assert.strictEqual(results.violations.length, 0, 
      `${results.violations.length} accessibility violations found`);
    
    console.log('Accessibility tests passed!');
  } catch (error) {
    console.error('Accessibility test failed:', error);
    throw error;
  } finally {
    if (driver) {
      await driver.quit();
    }
  }
})();
```

## 3. Integration with Cypress

```javascript
/// <reference types="cypress" />
/// <reference types="cypress-axe" />

describe('Accessibility tests', () => {
  beforeEach(() => {
    cy.visit('https://your-website.com');
    cy.injectAxe();
  });

  it('Has no detectable a11y violations on load', () => {
    // Check for accessibility violations
    cy.checkA11y();
  });

  it('Has no detectable a11y violations on specific elements', () => {
    // Test specific components or sections
    cy.get('#main-content').then($main => {
      cy.checkA11y($main, {
        runOnly: {
          type: 'tag',
          values: ['wcag2a', 'wcag2aa']
        }
      });
    });
  });

  it('Has no critical a11y violations', () => {
    // Only check for critical impact issues
    cy.checkA11y(null, {
      includedImpacts: ['critical', 'serious']
    });
  });
});
```

## 4. Integration with Jest and Puppeteer

```javascript
const puppeteer = require('puppeteer');
const axe = require('axe-core');

describe('Accessibility tests with Puppeteer', () => {
  let browser;
  let page;

  beforeAll(async () => {
    browser = await puppeteer.launch();
    page = await browser.newPage();
  });

  afterAll(async () => {
    await browser.close();
  });

  it('should have no accessibility violations', async () => {
    await page.goto('https://your-website.com');
    
    // Inject axe-core script
    await page.addScriptTag({ path: require.resolve('axe-core') });
    
    // Run accessibility tests
    const results = await page.evaluate(() => axe.run());
    
    // Process results
    if (results.violations.length > 0) {
      const violations = results.violations.map(violation => ({
        id: violation.id,
        description: violation.description,
        impact: violation.impact,
        nodes: violation.nodes.length,
        helpUrl: violation.helpUrl
      }));
      
      console.error('Accessibility violations:', violations);
      throw new Error(`${results.violations.length} accessibility violations found`);
    }
    
    expect(results.violations.length).toBe(0);
  }, 20000);
});
```

## 5. Integration with Playwright

```javascript
const { test, expect } = require('@playwright/test');
const axe = require('axe-core');
const { readFileSync } = require('fs');

test.describe('Accessibility tests', () => {
  test('should not have any WCAG A or AA violations', async ({ page }) => {
    await page.goto('https://your-website.com');
    
    // Inject axe-core into the page
    const axeScript = readFileSync(require.resolve('axe-core'), 'utf8');
    await page.evaluate(axeScript);
    
    // Run axe-core analysis
    const results = await page.evaluate(() => {
      return axe.run({
        runOnly: {
          type: 'tag',
          values: ['wcag2a', 'wcag2aa']
        }
      });
    });
    
    // Process results
    if (results.violations.length > 0) {
      const violations = results.violations.map(violation => ({
        id: violation.id,
        description: violation.description,
        impact: violation.impact,
        nodes: violation.nodes.map(node => node.html)
      }));
      
      console.error('Accessibility violations:', violations);
      throw new Error(`${results.violations.length} accessibility violations found`);
    }
    
    expect(results.violations.length).toBe(0);
  });
});
```

## Key Features in These Examples:

1. **Integration with popular testing frameworks** (Selenium, Cypress, Jest, Puppeteer, Playwright)
2. **Customizable rules** (can focus on WCAG 2.1 A/AA, specific elements, or impact levels)
3. **Detailed reporting** of violations including:
   - Description of the issue
   - Impact level (critical, serious, moderate, minor)
   - Help text and documentation links
   - Affected elements

To use these examples, you'll need to install the required packages:
- `axe-core`
- Framework-specific packages (`selenium-webdriver`, `cypress`, `jest`, `puppeteer`, `playwright`)
- Optional helper packages like `axe-webdriverjs` or `cypress-axe`

These scripts can be incorporated into your CI/CD pipeline to catch accessibility issues early in the development process.
