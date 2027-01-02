# What are least-privilege access and data masking, and why do they matter for human resources data?

## Interview-ready answer

Least privilege means giving a person or service only the access it needs. Data masking changes what an authorized query can see in a sensitive column. For example, a payroll role may need individual salaries, while a workforce analyst only needs department headcount. I'd give the analyst access to a limited reporting dataset rather than the payroll table; if a permitted report also includes employee emails, a masking rule can hide them from roles that don't need the full value. This reduces exposure, but the rules take ongoing testing and review. A masked column doesn't make the rest of a detailed dataset safe to share.

## Detailed explanation

Start with what each role must do, not with what the base table happens to contain. Suppose a human resources table contains employee ID, work email, department, and salary.

| Role | Needs | Example control |
|---|---|---|
| Payroll processor | Individual salary for payroll | Allow the required fields; restrict writes to approved operations |
| People analyst | Headcount by department | Grant access to the aggregate report, not the employee-level table |
| Directory support | Contact details for a limited scope | Provide only permitted rows and columns; mask email where full values aren't needed |

A **grant** allows an action on an object. A **row policy** controls which records an authorized query can see. A **dynamic masking policy** changes a protected column's output at query time under rules such as the active role; the stored value remains intact. Encryption serves a different job: it protects stored or transmitted bytes, not which authorized user should see a salary in a query.

Test the actual roles and paths: direct tables, views, scheduled exports, and downstream copies. Confirm that the analyst can read headcount but can't retrieve salary or the underlying roster. Small groups can reveal individual information even in a summary, so follow the organization's disclosure policy. Review grants when roles change, and avoid copying real employee data into development when synthetic data will do.

**Key takeaway:** First restrict access to what the job needs; then mask sensitive values that users don't need to see in the data they can access.

## Further reading

- [Snowflake: Dynamic Data Masking](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro) — explains query-time column masking and policy behavior.
- [Snowflake databases, schemas, warehouses, and roles](../snowflake/databases-schemas-warehouses-roles.md) — introduces role-based permissions.
