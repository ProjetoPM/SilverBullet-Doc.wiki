# 📑 Field Dictionary and Data Types

## 1. Introduction
This document details the technical and behavioral specifications for all field types used in the **Silver Bullet** tool. The goal is to standardize data entry, ensuring information integrity and a cohesive User Experience (UX). Whenever a Use Case references a field type, the rules described here must be applied automatically.

---

## 2. Summary
* [Date Fields](#3-date-fields)
* [E-mail Fields](#4-email-fields)
* [Currency](#5-currency)
* [Numeric](#6-numeric)
* [Range](#7-range)
* [Phone](#8-phone)
* [Simple Text](#9-simple-text)
* [RichEditor Text](#10-richeditor-text)
* [Simple Selection](#11-simple-selection)
* [Tag Selection](#12-tag-selection)
* [PopOver Selection](#13-popover-selection)
* [List (Sub-records)](#14-list)
* [File](#15-file)

---

## <a name="3-date-fields"></a> 3. Date Fields
**Description:** Used to capture specific dates (day, month, and year).
* **Details:** Must present a calendar component (DatePicker) for visual selection.
* **Rules:**
    * Display format must be `DD/MM/YYYY`.
    * By default, it does **NOT** prevent the selection of retroactive dates in "Start" or "Forecast" fields, unless otherwise specified in the functional requirement.

## <a name="4-email-fields"></a> 4. E-mail Fields
**Description:** Short text field specialized for electronic addresses.
* **Details:** Triggers the "email" type keyboard on mobile devices.
* **Rules:** * Mandatory format validation via Regex (`example@domain.com`).
    * Automatic conversion of all characters to lowercase.

## <a name="5-currency"></a> 5. Currency
**Description:** Numeric field formatted for financial values.
* **Details:** Must display the local currency prefix (e.g., `R$`).
* **Rules:**
    * Uses a comma as a decimal separator and a period as a thousands separator.
    * Allows only two digits after the comma.

## <a name="6-numeric"></a> 6. Numeric
**Description:** Input restricted to digits.
* **Details:** Can be configured for integers or decimals.
* **Rules:**
    * Prevents insertion of letters or special characters.
    * By default, accepts only positive values, unless the need for negative values is indicated.

## <a name="7-range"></a> 7. Range
**Description:** Slider control to select a value within a pre-defined range.
* **Details:** Commonly used for percentages (0% to 100%).
* **Rules:**
    * Must display the current selected value in real-time next to the control.
    * Features fixed "Minimum" and "Maximum" values.

## <a name="8-phone"></a> 8. Phone
**Description:** Text field with a mask for phone numbers.
* **Rules:**
    * Dynamic mask: `(99) 9999-9999` for landlines and `(99) 99999-9999` for mobile phones.
    * Accepts only numbers; parentheses and hyphens are visual aids.

## <a name="9-simple-text"></a> 9. Simple Text
**Description:** Single-line input for short information.
* **Details:** Used for names, titles, or brief descriptions.
* **Rules:**
    * Default limit of 100 characters (adjustable per feature).
    * Blocks line breaks (Enter key).

## <a name="10-richeditor-text"></a> 10. RichEditor Text
**Description:** Text area that allows advanced formatting (WYSIWYG).
* **Details:** Used for large text blocks requiring visual hierarchy (such as scope descriptions).
* **Rules:**
    * Allowed features: Bold, Italic, Lists (Bullets and Numbering).
    * Must include a character counter.
    * Integrated with the **Synchronous Editing** system, automatically syncing content during collaborative editing.
    * By default, limited to 2000 characters, unless a different value is specified.

## <a name="11-simple-selection"></a> 11. Simple Selection
**Description:** Dropdown list for choosing a single option.
* **Rules:**
    * The option list must be fixed and pre-defined.

## <a name="12-tag-selection"></a> 12. Tag Selection
**Description:** Dynamic component displaying selections as "tags."
* **Details:** * **Source:** Can fetch data from other documents (e.g., stakeholders list) or allow manual tag creation by the user.
    * **Visualization:** If the tag comes from another document, clicking it should open a summary (Read-only) of that record.
* **Rules:**
    * Can be configured for Single or Multiple selection.
    * Must allow quick removal of individual tags ("X" icon).
    * Must allow searching through values while typing.

## <a name="13-popover-selection"></a> 13. PopOver Selection
**Description:** Item selection requiring additional metadata or complementary info during association.
* **Details:** Upon selection, a balloon (PopOver) or small modal opens for specific info about that relationship.
    * **Example:** Selecting an "Activity Dependency" and defining the relationship type (FF/FS/SF/SS) in the PopOver.
* **Rules:**
    * The item is only "valid" after mandatory PopOver fields are filled.
    * Clicking a selected item reopens the PopOver for editing.
    * Must provide a visual signal (e.g., colors or icons) indicating if the field is valid/complete.

## <a name="14-list"></a> 14. List (Sub-records)
**Description:** Dynamic table within a form to manage n:1 sub-documents.
* **Details:** Allows creating a list of items linked to a parent record (e.g., opportunities in a Business Case).
* **Rules:**
    * Uses the [Lists](Components#5-lists) component for display.
    * Clicking `{Create}` or `{+}` opens a [Modal](Components#7-modals) with a [Form](Components#3-forms).
    * Specific fields and rules will be provided in each functional specification.

## <a name="15-file"></a> 15. File
**Description:** Component for uploading external documents.
* **Rules:**
    * Displays file name, size, and delete icon after upload.
    * Restriction of file types (e.g., `.pdf`, `.docx`) as needed.
    * Configurable maximum file size limit.