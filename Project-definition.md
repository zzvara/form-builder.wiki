# Motivation

...

# Goals

- Provide a robust and user-friendly platform for creating forms effortlessly.
- Streamline the form-building process by offering a feature-rich editor interface.

## In scope

- Form builder **Editor** interface (**editor-mode**).
- Form builder Editor **Toolbar**.
- Form builder Editor **Component** (an input, select, data picker, and so on).
- Form builder Editor **Workspace** (contains the continuously building form components).
- Form builder JSON **Manifest**: we save the Form's state from the Editor interface into a JSON manifest.
- Form builder View interface: renders the Form from the JSON manifest.
- Form builder Editor **Submit** configuration.

## Out scope
- Mobile view of the editing interface.
- Real-Time Collaboration
  - Collaborative features that enable multiple users to edit a form simultaneously.
- User management

# Functional requirements

- WYSIWYG (the editor-mode should look exactly like the final user-mode result).
- Save the Form builder's state into the browser's `local storage` (5M limit).

## Features

- Drag-and-Drop Functionality:
  - Enable users to intuitively drag and drop form components within the editor.
- Configurable Components:
  - Provide customization options for each form component, including validation rules, styling, conditional logic, etc.
- Undo/Redo Capability:
  - Allow users to easily revert or reapply changes made during the form-building process.
- Responsive Design:
  - The form builder interface is responsive, users can use it with different screen sizes.
- Versioning Support:
  - Versioning support for forms, enabling users to track and manage changes over time.
- Conditional Logic:
  - Allow users to define conditional logic, enabling dynamic visibility or required status of form components based on certain conditions.
- Accessibility Compliance:
  - Ensure the form builder adheres to accessibility standards.
- Integration with external data:
  - Allow users to populate the form dynamically from external APIs.
- Internationalization Support:
  - Allow users to create forms in different languages and ensure globalization.
- Form Analytics:
  - Integrate analytics features to track user interactions.
- Customizable Themes:
  - Allow users to customize the look and feel of forms by providing theme options for colors, fonts, and overall styling.
- Form Templates: 
  - Provide a library of pre-designed form templates that users can start with, making the form creation process even more efficient.
- Email send:
  - Selecting a version that can be sent by email instead of the downloadable file of the exported form.
- Image and File Upload: 
  - Include the ability for users to add image and file upload fields to their forms, with support for different file types and size restrictions.
- Auto-Save and Drafts: 
  - Automatically save form drafts so that users can pick up where they left off if they need to leave the form-building process temporarily.
- Test
  - Be able to provide correct answers / scores for the question components. Automatically correct the whole test based on the provided information.
- Restrict the questionnaire
  - By user or by time.
- Create collapsable sections
  - For questions that belong together thematically.
- NOT DISCUSSED - Grid on the interface:
  - Visualization of it can be switched in-off -> Dragged items could be placed in a systematic location.

# Technological stack

- We build on [NG-zorro (Angular)](https://ng.ant.design/components/overview/en) form and [input components](https://ng.ant.design/components/input/en).
- NG-zorro uses Ant design system. 

# Team

## Marcell

- React

## Dóra

- Angular

## Nelli

- React

## Sára

- Angular
- Material

## Dávid

- Angular

## Blanka

- [ ] To be specified.

# License

Apache 2.0?