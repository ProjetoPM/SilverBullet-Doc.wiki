# 🧩 Interface Components

## 1. Introduction to Components
Components represent the fundamental building blocks of the system's interface. They are modular and reusable elements that ensure visual and functional consistency across all screens. By using standardized components, we reduce the user's cognitive load (who will always encounter predictable behaviors) and facilitate technical maintenance and the execution of functional tests.

---

## 2. Summary
* [Forms](#3-forms)
    * [Field Types](#31-field-types)
    * [Hints and Placeholders](#32-hints-and-placeholders)
    * [Toolbox](#33-toolbox)
    * [Actions and Feedbacks](#34-actions-and-feedbacks)
* [Tabs](#4-tabs)
* [Lists](#5-lists)
* [Instant Feedback (Toast)](#6-instant-feedback-toast)
* [Modals](#7-modals)

---

## <a name="3-forms"></a> 3. Forms
Forms are the primary interaction points for data entry. They must be organized logically, grouping related information together.

### <a name="31-field-types"></a> 3.1 Field Types
Each form consists of various types of data input. To avoid redundancy in this documentation, the technical details of each field (such as validations and masks) are centralized in the specialization file.
* **Reference:** [See the Field Dictionary here](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/Fields).

### <a name="32-hints-and-placeholders"></a> 3.2 Hints and Placeholders
To ensure the quality of the entered data, every field must follow the visual aid standard:
* **Placeholders:** Should be used to display an example of valid data (e.g., "Ex: The project's goal is to create a tool capable of...") or an indication of the expected type of information (e.g., "Select a Manager"). They disappear as soon as the user fills the field.
* **Hints:** Small instructional texts located above the field via a help icon. They explain more complex business rules or the purpose of the field, aiming to facilitate understanding (e.g., "Minimum of 50 characters to ensure clarity" or "Describe here the objective for which the project is being developed").

### <a name="33-toolbox"></a> 3.3 Toolbox
The Toolbox is a utility toolbar integrated into the form (usually on the side or top). It allows the user to customize the document according to their needs, selecting which optional fields they wish to keep visible or hide in the current document.

### <a name="34-actions-and-feedbacks"></a> 3.4 Actions (Save, Reset, Back, and Feedbacks)
Defines the interaction lifecycle with the form:
* **{Save}**: Primary action. Validates mandatory fields and business rules before persistence.
* **{Reset}**: Clears unsaved changes, returning fields to the original state as registered in the database (requires user confirmation).
* **{Back}**: Returns to the listing screen or dashboard. It should alert the user if there are unsaved changes pending.
* **{Feedback}**: Function that opens a modal containing the technical evaluations and considerations provided by professors regarding the documentation.

---

## <a name="4-tabs"></a> 4. Tabs
Used to segment extensive documents into logical categories or to group correlated functions, avoiding excessive scrolling and facilitating navigation.
* **State Rule:** Switching between tabs must not cause a page refresh or the loss of data entered in the fields.

Tabs have two main types of use:
* **External Tabs**: Used outside documents/features. Generally applied in listings to group similar modules. Example: Work Breakdown Structure | Activities | Kanban | Gantt.
* **Internal Tabs**: Located within documents, potentially representing:
    * **Document Sub-parts**: Separate parts or "Sub-documents," avoiding overload of the main form. Commonly used for lists belonging to the document. Example: Opportunities in the Business Case document.
    * **Related Records (n:n)**: Demonstrate multiple records per project that correlate to a specific item. Example: Stakeholder Registration | Costs | Engagement.
    * **Quick Shortcuts**: Shortcuts to add information registered on other screens but essential for the current flow. Example: Resources in the Activities screen.

---

## <a name="5-lists"></a> 5. Lists
Components intended for visualization, searching, and management of multiple records.
* **Structure:** Must contain clear columns with sortable headers.
* **Row Actions:** Quick shortcuts for Edit, View Details, or Delete.
* **Filters and Search:** Dedicated upper space for dynamic filtering according to the main characteristics of the list.
* **Pagination/Scroll:** Treatment for large volumes of data, ensuring application performance.
* **Create action:**It has an action button in the top right corner to add more records to the list.

---

## <a name="6-instant-feedback-toast"></a> 6. Instant Feedback (Toast)
After any persistence or confirmation action, the system must emit a temporary visual feedback:
* **Success (Green):** E.g., "Record saved successfully."
* **Error (Red):** Details validation failures or server errors.


## <a name="7-modals"></a> 7. Modals
**Description:** Windows overlaid on the main interface (overlays) that interrupt the user flow to focus on a specific task or information without leaving the current context.

* **Usage:** Used for critical confirmations (e.g., deletion), quick data entries, or displaying detailed information (e.g., the [Feedback](#34-actions-and-feedbacks) component).
* **Behavior:**
    * **Backdrop:** Should darken the screen background to highlight the modal.
    * **Closing:** Can be closed via an "X" button at the top, by clicking outside the modal area, or by pressing the `Esc` key.
    * **Focus:** Upon opening, the keyboard focus must automatically move to the first interactive element inside the modal.
* **Types:**
    * **Informational:** Merely presents a message and an acknowledgment button.
    * **Confirmation:** Presents a question and two clear actions (e.g., "Confirm" and "Cancel").
    * **Form:** Contains input fields for quick data entry.