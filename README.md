# Ticket Management System (SQL Server / T-SQL)

A relational database design and analytical SQL query suite (`Ticket_Management`) for tracking support tickets, user roles, permissions, comments, and full audit history.

## Files

| File | Description |
| :--- | :--- |
| `Creation_of_tickets.sql` | DDL script creating the `Ticket_Management` database and 9 normalized tables |
| `Insertion_ofTickets.sql` | Sample seed data scripts for testing |
| `Queries_for_ticketing_system.sql` | Operational & analytical queries (joins, CTEs, filters, status updates) |
| `Overviewofthe ticketmanagementapplication` | Application overview notes |

## Database Schema

- **`Users`** — User credentials and contact metadata (`UserID` PK)
- **`Tickets`** — Title, description, status, priority, creator/assignee foreign keys, timestamps
- **`Comments`** — Discussion comments linked to `Tickets` and `Users`
- **`TicketCategories`** — Ticket categorization lookup
- **`TicketHistory`** — Audit trail tracking `FieldName`, `OldValue`, `NewValue`, `ModificationDate`, `ModifiedBy`
- **`UserRoles`**, **`Permissions`**, **`RolePermission`**, **`UserRolesToUser`** — Role-Based Access Control (RBAC) mapping tables

## Query Index (`Queries_for_ticketing_system.sql`)

- **Operations:** Open tickets, high-priority tickets, unassigned tickets, tickets updated in last 24 hours, status updates, comment inserts
- **Search & Filtering:** Keyword search with `LIKE`, tickets by creator/assignee, comments per ticket
- **Joins & RBAC:** Users with roles (`LEFT JOIN`, `INNER JOIN`, `FULL OUTER JOIN`), permissions per role, users with no roles or no comments
- **Audit & Analytics:** Ticket modification history (`RIGHT JOIN`), status distribution (`GROUP BY`), average comments per ticket (CTE)

## Getting Started

1. Run `Creation_of_tickets.sql` in SQL Server Management Studio (SSMS) or Azure Data Studio.
2. Run `Insertion_ofTickets.sql` to populate sample data.
3. Execute queries from `Queries_for_ticketing_system.sql` as needed.

## Author

**Shivangi Mishra** — Senior Data Engineer
- Portfolio: [shivangim12.github.io](https://shivangim12.github.io)
- LinkedIn: [linkedin.com/in/ShivangiM15](https://linkedin.com/in/ShivangiM15)
- Email: shivangi96mishraspn@gmail.com
