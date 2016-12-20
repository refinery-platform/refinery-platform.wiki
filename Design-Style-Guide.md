1. [Modals/Dialogs](#modals/dialogs)
2. [References](#references)

## Modals
Purpose: Focused view is needed and disrupting the page flow is not prohibitive. Used for managing settings, editing/creating simple objects, confirming an action, or any other set of information/actions that is not better suited in-page or in a separate page.

### Description 
- For interactions that are relatively quick
- Use sparingly and consider if an in-page solution is better with a hide/show form/text. (Modals don't work well on tablet and mobile devises)
- Escape should close the window
- Avoid scrolls in modal windows
- Clear and descriptive title which explains modal's purpose
- Include close button top right
- Include negative buttons on left and positive buttons on right
- Allow exiting by clicking on background (outside of modal window) 
- Avoid making the modal window too large and consider a different screen instead
- Open click action

### Header / title bar

- Short and concise title
- Sentence case title
- Dismiss (X) icon if a non-destructive ‘cancel/done’ is applicable

### Content
- Contains text or UI controls focused on a particular task, process, or entitiy
- Scroll independently depending on the content, creating a pinned header/footer

### Footer
- Contains action buttons
- Primary action buttons are right aligned
- Cancel/previous buttons are left aligned
- Use button styles that match the actions/priority, but if there more than two buttons with similar actions/priority, use the default button style for them all
- Buttons should use action verbs that describe by themselves what will happen on click (e.g., ‘Delete user’ instead of ‘Ok’)

## References
* [USPTO Design Library Docs] (http://uspto.github.io/designpatterns/docs/)
* [Bootstrap Library] (http://getbootstrap.com/)
* [Angular UI Library] (https://angular-ui.github.io/bootstrap/)