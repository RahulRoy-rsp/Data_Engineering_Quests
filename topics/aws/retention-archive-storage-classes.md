# How should data retention and S3 archive storage be planned?

## Interview-ready answer

Choose retention based on legal obligations, privacy, business usefulness, and recovery requirements, then document how records can be found and restored. For example, frequently queried recent data might stay in S3 Standard while older, rarely accessed data moves to an archive class through a lifecycle policy. Lower storage prices can come with retrieval fees, minimum-duration charges, and restore delays; never archive files needed by a live table without checking reader and table-format behavior.

## Detailed explanation

A **retention period** defines how long data is kept; an **archive** holds data still needed but rarely accessed. A lifecycle policy applies rules to selected S3 objects, such as transitioning storage class or expiring objects. The right period is a policy decision, not a universal number. Account for applicable law, contracts, legal holds, privacy deletion obligations, operational recovery, and data owners.

Consider a fictional dataset with a policy of two years' retention and infrequent access after three months. The owner approves the classification, cutoff, holds, and access needs. The team records dataset name, date range, schema version, owner, S3 location, classification, and restore instructions in a searchable catalog. They test a copy/restore and verify keys, row counts, and checksums or values before enabling a reviewed lifecycle transition. At expiry, apply only an approved deletion policy; verify versioned objects, replicas, backups, holds, and downstream catalog entries separately. A lifecycle rule alone does not prove all copies have been deleted or the archive is recoverable.

| Example class | Access pattern and trade-off |
|---|---|
| S3 Standard | Frequently accessed; immediate access, higher storage cost than many archive options. |
| Standard-IA | Infrequent but immediate access; retrieval and minimum-duration charges apply. |
| Intelligent-Tiering | Changing access; per-object monitoring costs and optional archive tiers with different restore behavior. |
| Glacier Instant Retrieval | Rare access with immediate retrieval, subject to retrieval and minimum-duration costs. |
| Glacier Flexible Retrieval / Deep Archive | Rarely accessed data where restore delays are acceptable; restore is required before normal access. |

Check current regional pricing, eligibility, object-size rules, availability, transition charges, and retention controls before choosing. Test restoration time against the actual recovery objective. If table-format files, metadata, or snapshots are transitioned or deleted independently, queries and time travel may fail; use format-aware maintenance and confirm Athena's current support. A catalog entry improves discovery but may become stale or point at archived, inaccessible data, so label access and restore status clearly.

## Further reading

- [S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) — access patterns, retrieval behavior, and cost considerations.
- [Athena Iceberg considerations](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) — format-specific restrictions, including archived objects.
