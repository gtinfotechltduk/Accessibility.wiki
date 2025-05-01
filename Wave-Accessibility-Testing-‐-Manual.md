Wave Accessibility Testing - Manual Step-by-Step Guide
Wave (Web Accessibility Evaluation Tool) is a free tool that helps evaluate the accessibility of web content. This guide covers manual testing using the Wave browser extension (Chrome, Firefox, Edge).
 
Step 1: Install the Wave Extension
1.	For Chrome/Firefox/Edge:
o	Go to the Wave extension page: 
	Chrome: [WAVE Chrome Extension](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh)
	Firefox: [WAVE Firefox Add-on](https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/)
	Edge: [WAVE Edge Extension](https://microsoftedge.microsoft.com/addons/detail/wave-accessibility-tool/gkblfhmfmaoofjbfbgfclfofklnkijog)
o	Click "Add to Chrome/Firefox/Edge" and confirm installation.
2.	Verify Installation:
o	The Wave icon should appear in your browser toolbar.
 
Step 2: Run Wave on a Webpage
1.	Navigate to the webpage you want to test.
2.	Click the Wave icon in your browser toolbar. 
o	Alternatively, right-click on the page and select "Wave this page".
3.	Wait for Wave to analyse the page (a sidebar or overlay will appear).
 
Step 3: Review Wave Results
Wave categorizes issues into:
•	Errors (Red) – Critical accessibility failures.
•	Alerts (Yellow) – Potential issues needing review.
•	Features (Green) – Accessibility best practices.
•	Structural Elements (Blue) – Headings, lists, etc.
•	ARIA (Purple) – ARIA-related elements.
Key Checks:
1. Errors (Must Fix)
•	Missing alternative text (alt text) for images.
•	Empty links or buttons (e.g., <a href="#"> with no text).
•	Low contrast text (hard to read against background).
•	Form fields missing labels.
•	Duplicate IDs (can break screen readers).

2. Alerts (Review & Fix if Needed)
•	Suspicious link text (e.g., "click here").
•	Redundant title text (same as alt text).
•	Very small text (less than 10px).
•	JavaScript-dependent content (may not work without JS).

3. Features (Good Practices)

* Proper heading structure (h1 to h6)
* List items (<ul>,<ol>) correctly marked up.
* Landmark roles (<nav>, <main>, <footer>).


4. Structural Elements
•	Check if headings are in logical order.
•	Ensure lists are properly nested.
5. ARIA (Advanced Accessibility)
•	ARIA labels used correctly.
•	No redundant ARIA (e.g., aria-label overriding visible text).
 
Step 4: Manually Verify Issues
Wave is a great starting point, but manual checks are essential:
1.	Keyboard Navigation Test
o	Press Tab to navigate through interactive elements.
o	Ensure focus is visible and logical.
o	Check for keyboard traps (can't exit with Tab/Esc).
2.	Screen Reader Test
o	Use NVDA (Windows) or VoiceOver (Mac) to verify: 
	Image descriptions (alt text).
	Form labels.
	Heading hierarchy.
3.	Color Contrast Check
o	Use a tool like WebAIM Contrast Checker ([link](https://webaim.org/resources/contrastchecker/)) if Wave flags low contrast.
4.	Form Validation
o	Submit forms with errors—check if error messages are clear and accessible.
 
Step 5: Document & Report Findings
1.	List all errors and alerts.
2.	Include screenshots (Wave highlights issues).
3.	Suggest fixes (e.g., "Add alt text to logo image").
4.	Retest after fixes.
 
Step 6: Retest After Fixes
•	Run Wave again to confirm issues are resolved.
•	Perform manual keyboard/screen reader tests.
 
Alternative: Wave Web Version
If you can't use the extension:
1.	Go to [Wave Web Tool](https://wave.webaim.org/).
2.	Enter the URL and click "Enter".
3.	Review results (similar to extension).