Provide a short description of the system: its purpose, users,
and core functions:

This system will be a web-based application designed to support the cataloging and circulation of physical books (digital books and serials will not be considered as part of the scope, for my sake). The system provides a public Online Public Access Catalog [(OPAC)](https://en.wikipedia.org/wiki/Online_public_access_catalog), allowing users to search for books and view their availability without authentication.

The system supports three primary user roles: patrons, librarians, and administrators. Registered patrons can authenticate and view their own active loans. Librarians manage patron registration, catalog records, physical book inventory, checkouts, returns, and patron account information. Administrators manage staff accounts, role assignments, and system configuration.

The system follows the principles of least privilege and role-based access control to restrict access to protected operations and sensitive patron information. Payment processing (for expired loans) will be excluded from the project scope.
***
Draw a diagram of the major system components and interactions.
You may use UML diagrams (e.g., use case diagram).

[my stupid canva that i love](https://canva.link/2phvjllpj4noxxk)

<img width="400" height="600" alt="Library Management System" src="https://github.com/user-attachments/assets/90d2b6cd-d00c-463c-8d5e-c72f6aa1e540" />
<img width="400" height="600" alt="The Major Components" src="https://github.com/user-attachments/assets/29d007a6-f160-446f-be22-73aef769598d" />

***
Identify and list system requirements:
| # | Functional Requirement |
| --- | --- |
FR-01 | The system shall allow users to search for books by title, author, ISBN, or keyword.
FR-02 | The system shall display the availability of physical book copies.
FR-03 | The system shall allow authorized librarians to checkout available copies to patrons.
FR-04 | The system shall allow authorized librarians to record returned copies.
FR-05 | The system shall allow authorized librarians to add, update, and remove catalog records.
FR-06 | The system shall allow authorized librarians to register new patrons.
FR-07 | The system shall assign a unique identifier to each patron account.
FR-08 | The system shall allow registered patrons, librarians, and administrators to authenticate using their assigned credentials.
FR-09 | The system shall allow authenticated patrons to view their own account information and active loans.
FR-10 | The system shall allow authorized librarians and administrators to deactivate patron accounts.
FR-11 | The system shall allow authorized librarians and administrators to reactivate inactive patron accounts.
FR-12 | The system shall allow users to view public catalog details, including title, author, ISBN, and available copies.
FR-13 | The system shall allow authorized librarians to update patron contact information after verifying the patron’s identity.
FR-14 | The system shall allow authorized librarians to search and view patron records necessary for circulation.
FR-15 | The system shall allow authorized librarians to register and update individual physical book copies.
FR-16 | The system shall allow authorized administrators to create, deactivate, and manage librarian accounts and role assignments.
FR-17 | The system shall record the checkout date, due date, and return date associated with each loan.

| # | Nonfunctional Requirement |
| --- | --- |
NFR-01 | The system shall enforce role-based access control for all protected operations.
NFR-02 | The system shall deny access to protected resources unless the requesting user has explicit authorization.
NFR-03 | The system shall restrict patrons to accessing their own account information and active loans.
NFR-04 | The system shall restrict librarian access to patron information necessary for authorized library operations.
NFR-05 | The system shall store account passwords using a suitable salted password-hashing algorithm.
NFR-06 | The system shall protect authenticated communications using TLS.
NFR-07 | The system shall record security relevant account changes, including the acting user, affected account, timestamp, and operation performed.
NFR-08 | The system shall return catalog search results within 2 seconds for at least 95% of requests under normal operating conditions.
NFR-09 | The system shall maintain consistent inventory and loan records if a checkout or return operation fails.
NFR-10 | The system shall achieve 99% monthly availability, excluding scheduled maintenance.
NFR-11 | The system shall perform daily backups of library records and support restoration following data loss.
NFR-12 | The public catalog shall provide clear search results, book details, and availability information.
NFR-13 | The system shall allow users to navigate the public catalog using a keyboard without requiring a mouse.



 