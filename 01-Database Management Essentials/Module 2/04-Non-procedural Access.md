Non-procedural database access reduces programming effort required when working with databases. Non-procedural access allows users, even those with limited technical backgrounds, to submit queries by specifying only what data they want to retrieve rather than how the computer should physically retrieve it.

Most database management systems provide software clients that allow users to use SQL statements easily. These clients also offer functional toolbars containing buttons to execute queries, view statement execution history, manage transaction commits, undo changes, and format workspace text.

---
Despite the power and efficiency of non-procedural SQL queries, they cannot completely support the development of highly complex, data-intensive applications on their own. Tasks such as building interactive e-commerce shopping carts, automating transactional workflows, or executing sophisticated data mining algorithms to detect hidden patterns require procedural capabilities. 

To address these needs, database vendors offer database programming languages that embed non-procedural SQL within a procedural framework, such as Oracle’s PL/SQL. These languages allow developers to establish secure database connections, map programming variables directly to database columns, manage exceptions, and modularize code.