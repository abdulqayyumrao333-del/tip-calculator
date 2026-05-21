



\## 1. How to run



Clone the repository and open `index.html` directly in a browser.



Or use VS Code with the Live Server extension:



1\. Open the project folder

2\. Right click `index.html`

3\. Select "Open with Live Server"



No build tools or installation are required.



\---



\## 2. Stack \& design choices



I used plain HTML, CSS, and JavaScript because I am still learning frontend development and this stack was the most comfortable for me. I wanted to focus on interaction, validation, and responsiveness without adding framework complexity.



One design decision was using a grid layout for the cards and results section. This allows the UI to adjust cleanly between mobile and desktop screens without breaking the layout.



Another interaction decision was making the calculations update live while typing instead of using a calculate button. This makes the experience faster and smoother for users.



\---



\## 3. Responsive \& accessibility



On smaller mobile screens like 360px, the layout stacks vertically and buttons wrap so inputs stay readable and usable. On larger screens like 1440px, the calculator uses a two-column layout with more spacing.



For accessibility, I added labels, visible focus states, and keyboard-accessible buttons so users can navigate without a mouse.



One thing I did not fully implement was complete screen reader optimization because I am still learning accessibility best practices.



\---



\## 4. AI usage



I used ChatGPT to help generate and improve parts of the HTML, CSS, validation logic, and layout structure.



One thing I changed from the AI output was the responsive layout behavior. The original suggestion used more fixed sizing, but I adjusted the layout to use responsive grid behavior and wrapping so it worked better on smaller screens.



I also modified validation messages and simplified parts of the structure to better match my understanding and learning level.



\---



\## 5. Honest gap



I am still a beginner in frontend development and used AI heavily while building this project. I understand the overall structure and logic, but there are parts I would like to improve by learning more deeply instead of depending on AI assistance.



With another day, I would improve the accessibility, add smoother animations, and refactor the JavaScript into cleaner reusable functions.



