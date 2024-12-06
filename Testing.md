# WCAG
Testing the webinar detail page

## lighthouse test
![image](https://github.com/user-attachments/assets/dba60529-c237-4cfc-852c-62b79ade6b01)

### Found errors

Form elements do not have associated labels

![image](https://github.com/user-attachments/assets/18821c3e-ae7c-454b-bbf5-e0781281203f)

***


Links do not have a discernible name

![image](https://github.com/user-attachments/assets/fa5e42d9-a272-40f5-bec9-6d754b0aa04c)

***



Touch targets do not have sufficient size or spacing.

![image](https://github.com/user-attachments/assets/a92a9bbd-bb26-47db-82dd-82dd855c4d2f)

***


### Passed audits(12)
![image](https://github.com/user-attachments/assets/fc269fe6-3746-4b53-ba6d-201c57439167)



### to test manually 
![image](https://github.com/user-attachments/assets/a259045e-fc36-4cbf-ba45-f749dbb994dc)


## manual tests

### Keyboard navigation
* Navigation is functional via the keyboard; links and buttons are accessible using the Tab key.
* Issues: Focus states are not always visually prominent, making it harder to identify the current focus.

### Colour contrast
* Some text does not meet the required contrast ratio (4.5:1 for normal text). For example, smaller text on light backgrounds might be difficult for users with low vision.

![image](https://github.com/user-attachments/assets/0c1bb8f3-f12f-427a-9960-96a120bf1615)


### screenreader
* The structure is reasonably accessible with semantic tags like <nav>, <section>, and headings.
* Issues: Alt attributes for images are present but lack descriptive clarity, e.g., some icons have empty or non-informative alt attributes.

## heading and landmarks
* Subheadings: Appear inline or as bullet points but are not marked as true headers.
* Text content divided into sections, but lacking clear ARIA landmarks.

## Interactive elements
interactive elements like navigation links ("Home," "Log In") and buttons that lack clear visual focus states. Some text, styled as buttons, does not utilize semantic <button> tags.

To improve: 
* Add focus indicators for all interactive elements.
* Use semantic HTML for buttons and links.
* Ensure keyboard navigation works smoothly.


### other
* Magnification: Content scales well when zooming in up to 200%, maintaining readability and layout.
* Additional observation: Some interactive elements lack proper ARIA roles or labels, impacting assistive technology users.





