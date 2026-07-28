Data systems need explicit constraints to stay reliable. If two customers receive the same account number, their records, payments, and balances collide, making audit trails and account security impossible to maintain. 

If a shipping label references an order number that does not exist in the database, the shipment gets lost and inventory counts drift out of sync. Relational databases prevent these errors by enforcing integrity rules directly in the schema.

Three core concepts define how these rules work: 

- A null value represents missing or unknown information. It is not zero or an empty string, but simply an indication that data is unrecorded or inapplicable for that row. 
- A primary key is a column, or set of columns, holding a unique identifier for every row.
- A foreign key is a column in one table that references a primary key in another table, usually sharing the same name and data type to make the link clear.

Relational databases rely on two primary rules to maintain clean data: entity integrity and referential integrity. Entity integrity requires every table to have a primary key and forbids null values in key columns. This ensures every row represents a distinct, traceable record. Referential integrity requires foreign key values to match an existing primary key in the parent table, though foreign keys may be null when a relationship is optional.

In practice, integrity violations appear as duplicate keys, blank fields, or unlinked references. In a table with a composite primary key, such as an enrollment table using student ID and course offering ID together, a null in either column violates entity integrity because primary keys must be complete. A referential integrity violation happens when a foreign key contains an orphan value, like an enrollment record referencing a student ID that does not exist in the main student table.

Database diagrams map these connections visually, which makes writing join queries easier. Standard notation marks primary keys with P, foreign keys with F, and columns that serve as both with PF. Lines between tables show the direction of the relationship, placing the parent table next to the arrow and the child table next to the foot symbol. A solid line indicates a mandatory relationship, so the foreign key in the child table cannot be null. A dashed line indicates an optional relationship, allowing null values when a connection is not yet assigned, such as a class schedule that lacks a teacher.

## Integrity constraints

Explicit constraint names keep SQL error logs readable. When an application fails, an on-call database administrator needs to know immediately what broke. A clear constraint name points to the exact table and rule behind the error, while system-generated default names produce cryptic codes that waste time during an outage.

The `CREATE TABLE` statement handles five main constraint types: primary key, foreign key, unique, required (`NOT NULL`), and check. Primary keys identify rows. Unique constraints enforce distinct values on candidate keys, like a student email column in a table where student ID is already the primary key. Foreign keys connect child tables to parent tables. Required constraints reject null entries, and check constraints enforce specific column rules, such as keeping GPAs between 0.0 and 4.0 or restricting class standing to a list of allowed values.

Single-column constraints can sit in-line or externally, but multi-column constraints must go at the end of the statement. The same rule applies to check constraints that compare two different columns in the same table.

Check constraints are strictly limited to the table being created. A check constraint can evaluate values using comparisons, ranges, or lists, but every column in the expression must belong to that table. SQL compilers will reject any check constraint that tries to reference columns from a different table.

