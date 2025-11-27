# Instructor Guide: Introduction to the Web and Developer Workflow

## Module Overview
In this module, students examine how the web operates through the client-server model, HTML rendering, and browser tools. A key differentiator in this curriculum is the exploration of how AI can be used to summarize or visualize code execution to accelerate conceptual understanding.

## Learning Objectives
By the end of this session, students will be able to:
* Analyze how web requests and responses function within the client-server architecture.
* Identify and explain browser developer tools used for inspecting code.
* Utilize AI tools to evaluate and clarify network and rendering processes.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| :--- | :--- | :--- |
| **45 min** | **The Client-Server Model & Rendering** | Use the "Restaurant" analogy. Draw the architecture on a whiteboard. Walk through the Critical Rendering Path (HTML -> DOM -> Paint). |
| **30 min** | **Browser Developer Tools & AI** | Live demo of Chrome DevTools. Show "Elements" and "Network" tabs. Demonstrate pasting a confusing HTTP header into an AI tool for explanation. |
| **45 min** | **Lab: Exploring the Web Ecosystem** | Facilitate the lab. Circulate to help students interpret status codes. Review the generated technical reports. |

---

## Delivery Notes & Teaching Tips

### 1. The Client-Server Architecture
* **The "Restaurant" Analogy:** This is a classic for a reason. Stick to it.
    * *Client* = Customer.
    * *Server* = Kitchen.
    * *Request* = Order.
    * *Response* = Food.
    * *DevTools* = Checking the receipt or ingredients list.
* **Visual Aids:** Use the Mermaid diagrams provided in the student materials. If teaching live, draw the Request/Response cycle on the board, emphasizing that the "Response" isn't just the visual page, but the *code* (HTML/CSS/JS) that the browser interprets.

### 2. Browser Rendering
* **Concept Check:** Beginners often think the HTML file *is* the website. Clarify that the browser is an *interpreter*.
* **AI Integration Tip:** Encourage students to take a snippet of HTML code from a slide and ask their AI: *"Describe the step-by-step process a browser takes to render this specific code snippet."* This reinforces the "Parsing -> DOM -> Layout -> Paint" concept.

### 3. Developer Tools (DevTools)
* **Live Demo:** Do not rely on slides here. Open a real website (e.g., a news site or Wikipedia).
* **The "Hacker" Moment:** When demonstrating the **Elements** panel, change a headline text live. Students love this. Immediately refresh the page to show it isn't permanent. This proves the difference between *local* rendering and *server-side* files.
* **Network Tab Overwhelm:** The Network tab moves fast. Show them how to use the "Filter" buttons (specifically `Doc` for HTML and `Img` for images) to reduce noise.

---

## Lab Guide: Exploring the Web Ecosystem
**Lab Objective:** Investigate how websites load and render using browser DevTools. Use an AI assistant to explain HTTP requests, responses, and HTML rendering, documenting insights in a brief technical report.

### Setup
* Ensure all students have Google Chrome (or Firefox) installed.
* Ensure students have access to their preferred AI tool (ChatGPT, Gemini, Claude, etc.).

### Common Student Issues & Solutions
* **Issue:** "I can't right-click to Inspect."
    * *Solution:* Some sites block this. Use standard sites like Wikipedia or Example.com. Alternatively, use the keyboard shortcut (`F12` or `Cmd+Opt+I`).
* **Issue:** "The Network tab is empty."
    * *Solution:* The Network tab only records traffic *while* it is open. Remind students to open the tab *first*, then refresh the page.
* **Issue:** AI hallucinations.
    * *Solution:* If the AI gives a complex or weird answer for a status code, teach students to cross-reference. "Ask the AI: *'Are you sure? Can you verify that against standard HTTP status definitions?'*"

### Debrief Questions
At the end of the lab, ask:
1.  "Did the AI explain the 'Headers' better than the documentation did?"
2.  "Why do you think images load separately from the HTML file in the Network tab?" (Leads into the concept of asynchronous requests).

---

## Resources for the Instructor
* **Reference:** [Chrome DevTools Overview](https://developer.chrome.com/docs/devtools/overview/)
* **Reference:** [MDN HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
* **AI Prompt Bank:** Keep these handy to share with students who are stuck:
    * *"Explain the difference between HTML and the DOM to a 5-year-old."*
    * *"I see a '404' error in my Network tab. What are the most common reasons for this?"*