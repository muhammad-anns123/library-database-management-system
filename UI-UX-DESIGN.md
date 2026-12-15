# UI/UX Design Specification
## LibraryDesk — Library Database Management System

**Design direction:** Ultra-clean, premium SaaS dashboard  
**Product type:** Responsive web application  
**Primary users:** Librarians, administrators, students and library members  
**Version:** 1.0

---

## 1. Product experience goals

The interface should make everyday library tasks quick, predictable and easy to understand.

- **Clarity:** Users should understand where they are and what they can do.
- **Efficiency:** Common actions such as finding a book, issuing a copy and recording a return should require as few steps as practical.
- **Consistency:** Buttons, forms, tables, status labels and navigation should behave consistently on every screen.
- **Trust:** Show clear confirmation, validation and error feedback for actions that affect library records.
- **Accessibility:** Use readable text, visible focus states, keyboard-friendly controls and labels for form fields.
- **Responsive design:** Keep the application usable on desktop, tablet and mobile.

## 2. Visual identity

### Brand personality
Professional, calm, modern, organized and welcoming.

### Colour tokens

| Token | Value | Usage |
|---|---|---|
| Primary | `#4169E1` | Main actions, active navigation, links |
| Deep navy | `#172746` | Sidebar and strong brand surfaces |
| Main text | `#17233B` | Headings and primary content |
| Secondary text | `#78849A` | Supporting text and metadata |
| Page background | `#F6F8FC` | Main application canvas |
| Surface | `#FFFFFF` | Cards, panels and modals |
| Border | `#E8EDF4` | Dividers and card outlines |
| Success | `#279B70` | Available, returned and successful states |
| Warning | `#D47A36` | Low stock and due-soon states |
| Danger | `#D45B5B` | Destructive actions and errors |

Do not communicate status using colour alone. Always include a text label such as “Available”, “Borrowed” or “Returned”.

### Typography
- **Display and headings:** Manrope, weights 600–800.
- **Body and controls:** DM Sans, weights 400–700.
- Use a clear hierarchy: page title, section title, body text, helper text.
- Keep long paragraphs out of dashboard cards.

### Shape and elevation
- Cards and panels: 12px radius, subtle border.
- Inputs and buttons: 8px radius.
- Small status labels: pill shape.
- Use restrained shadows only for overlays, dialogs and floating elements.
- Maintain generous whitespace and consistent alignment.

## 3. Application information architecture

### Main navigation
1. Dashboard
2. Books
3. Members
4. Borrowing

### Global application shell
- Left navigation sidebar with product identity and active page state.
- Top header with current page title, date/context and signed-in user.
- Main content area with consistent page gutters.
- Footer with product name and version.
- Toast region for success and error feedback.

On smaller screens, navigation should become a compact horizontal navigation row or a collapsible menu. Tables should scroll horizontally rather than compressing important data into unreadable columns.

## 4. Screen specifications

### 4.1 Authentication

**Purpose:** Allow staff and members to access the application securely.

Elements:
- Product mark and product name.
- Welcome heading and short supporting sentence.
- Email field.
- Password field.
- Primary sign-in action.
- Link to account registration.
- Inline validation and authentication feedback.

UX requirements:
- Label every field; do not rely only on placeholder text.
- Preserve entered email after a failed sign-in.
- Show useful error messages without exposing sensitive backend details.
- Explain when email verification is required after registration.
- Make keyboard focus visible.

### 4.2 Dashboard

**Purpose:** Give library staff a quick overview of collection and circulation activity.

Layout:
- Welcome message and primary “Manage books” action.
- Four summary cards:
  - Total book titles.
  - Registered members.
  - Currently borrowed copies/records.
  - Available copies.
- Recent borrowing activity table.

UX requirements:
- Summary values must come from the database, not hard-coded sample values.
- Use clear empty states when there is no borrowing activity.
- Keep the most useful actions near the top of the page.
- Do not present a chart unless the underlying data is available and meaningful.

### 4.3 Book catalogue

**Purpose:** Search and maintain the library collection.

Main elements:
- Page title and supporting description.
- Search input for title, author, ISBN and category.
- Add-book action for authorized staff.
- Catalogue table with title, author, category, ISBN, total copies and available copies.
- Edit and delete actions for authorized staff.

Add/edit form fields:
- Book title (required).
- Author (required).
- Category (required).
- ISBN (optional; unique when supplied).
- Publisher (optional).
- Total copies (required, non-negative integer).
- Available copies (required; between zero and total copies).

UX requirements:
- Validate available copies cannot exceed total copies.
- Confirm destructive deletion.
- Do not allow deleting books with borrowing history.
- Display an informative no-results state.
- Make availability easy to scan.

### 4.4 Members

**Purpose:** Give authorized staff a directory of library members.

Directory fields:
- Member name.
- Email address.
- Phone number.
- Student ID.
- Role.

UX requirements:
- Search by name, email, phone or student ID.
- Keep personal information visible only to authenticated users with the appropriate permissions.
- Clearly distinguish member, librarian and administrator roles.
- Do not expose password fields or authentication secrets in the member directory.

### 4.5 Borrowing and returns

**Purpose:** Track the issue and return lifecycle of each copy.

Borrowing table fields:
- Member.
- Book.
- Issue date.
- Due date.
- Return date.
- Status.
- Staff action.

Issue flow:
1. Staff selects a registered member.
2. Staff selects a book with available copies.
3. Staff selects a due date.
4. Staff confirms the issue.
5. The system records the transaction and decreases available copies.

Return flow:
1. Staff finds an active borrowing record.
2. Staff selects “Record return”.
3. The system asks for confirmation.
4. The system records the return date and increases available copies.

UX requirements:
- Make “Borrowed” and “Returned” states explicit.
- Do not allow a past due date at issue time.
- Prevent a copy from being issued when no stock is available.
- Prevent a borrowing record from being returned more than once.
- Show clear feedback after the operation succeeds or fails.

## 5. Reusable component patterns

| Component | Design and behaviour |
|---|---|
| Primary button | Solid primary colour; one main action per section |
| Secondary button | Neutral surface for cancel/back actions |
| Destructive button | Danger treatment; always confirm important deletion |
| Search field | Leading search icon may be used; clear placeholder and label |
| Data table | Clear headers, consistent row spacing, responsive overflow |
| Status pill | Text plus colour; never colour alone |
| Summary card | Short label, prominent number, small explanatory text |
| Modal/dialog | Focused task, clear title, close/cancel and submit actions |
| Toast | Brief success/error feedback; does not replace field validation |
| Empty state | Explain why no data appears and offer a relevant next action |
| Form validation | Inline message near the field that needs correction |

## 6. Interaction and feedback rules

- Disable or show a loading state on submit actions while a request is in progress.
- Prevent accidental double submission.
- Keep form values when validation fails.
- Confirm irreversible or destructive actions.
- Use optimistic updates only when the UI can safely recover from server failure.
- Refresh the affected data after successful database mutations.
- Display understandable messages for network, permission and validation errors.
- Do not silently ignore errors.

## 7. Responsive behaviour

### Desktop: 1024px and wider
- Persistent left sidebar.
- Four dashboard cards in one row where space allows.
- Full data tables.

### Tablet: 651px–950px
- Narrower sidebar or compact navigation.
- Dashboard cards in two columns.
- Tables remain scrollable.

### Mobile: 650px and below
- Compact navigation.
- Single-column page content.
- Dashboard cards in two columns when readable, otherwise one.
- Full-width forms and search fields.
- Modal forms fit within the viewport and remain scrollable.
- Tables scroll horizontally with their column labels intact.

## 8. Accessibility checklist

- [ ] Every form control has a programmatic and visible label.
- [ ] All interactive elements can be reached by keyboard.
- [ ] Focus indicators are visible.
- [ ] Text contrast is sufficient against its background.
- [ ] Status is conveyed through words as well as colour.
- [ ] Buttons have clear action names.
- [ ] Dialogs have descriptive titles and can be closed accessibly.
- [ ] Error messages explain how to correct the problem.
- [ ] Layout remains usable at browser zoom.

## 9. Role-aware experience

| Capability | Member | Librarian | Admin |
|---|---:|---:|---:|
| View book catalogue | Yes | Yes | Yes |
| View own borrowing records | Yes | Yes | Yes |
| View member directory | No | Yes | Yes |
| Add/edit/delete books | No | Yes | Yes |
| Issue and return books | No | Yes | Yes |
| Promote staff roles | No | No | Yes |

The database's Row Level Security policies are the actual security boundary. Hiding a button in the frontend is not a substitute for backend authorization.

## 10. Future UX enhancements

These are proposed future improvements, not part of the current MVP:
- Advanced filters and sorting.
- Pagination for large catalogues.
- Member self-service borrowing history.
- Online book reservation.
- Overdue reminders and fine payment workflow.
- Barcode/QR scanning.
- Analytics and downloadable reports.
- Improved mobile navigation and dedicated mobile layouts.

## 11. Design acceptance criteria

The UI/UX is ready for project demonstration when:
- A new user can identify the sign-in and registration paths.
- Staff can locate a book using the search field.
- Staff can add and edit a book with clear validation.
- Staff can issue an available book to a registered member.
- Staff can record a return and see availability update.
- Users can understand empty, loading, success and error states.
- Core screens remain usable on desktop and mobile.
- Unauthorized users cannot perform staff operations through the database API.
