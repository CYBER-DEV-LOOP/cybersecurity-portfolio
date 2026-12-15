# Cloud Database and Hosting Analysis: AWS vs Azure

A comparison of AWS and Azure managed services for relational data, NoSQL data, and web hosting, with a platform recommendation for **Lopes Manufacturing**, a fictional 125-employee company that builds custom helicopter parts for the U.S. military.

## Business drivers

- Grow annual sales from $26.4M to $30M
- Cut specialty part delivery from 28 days to 21
- Answer every customer inquiry within 24 hours
- Small IT staff, defense-supplier compliance needs

## Comparison

| Category | AWS | Azure | Finding |
|----------|-----|-------|---------|
| SQL | Amazon RDS (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora); Multi-AZ automatic failover | Azure SQL Database, Azure Database for PostgreSQL and MySQL; built-in HA and patching | RDS offers more engines; Azure SQL fits SQL Server and Microsoft identity environments |
| NoSQL | DynamoDB: serverless key-value and document, single-digit ms latency, global tables, no JOINs | Cosmos DB: NoSQL, MongoDB, Cassandra, Gremlin, and Table APIs; multi-region writes; 99.999% availability | Cosmos DB's multiple APIs lower migration risk |
| Web hosting | Elastic Beanstalk: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker; full control of the underlying EC2 resources | App Service: fully managed; deployment slots for zero-downtime swaps and rollback | App Service puts more of the management on the provider, which suits a small team |

## Proposed use of each service

- **SQL:** orders, inventory, QA records, warranty data
- **NoSQL:** supply chain tracking and support tickets
- **Web hosting:** customer portal for order status, warranty claims, and inquiries

## Recommendation: Azure

- Azure Government lists Azure SQL Database, MySQL, PostgreSQL, Cosmos DB, and App Service among its services for DoD Impact Level 5 workloads, which matters for a supplier handling controlled military specifications.
- One identity system and one console with Microsoft 365 and Teams.
- AWS GovCloud is a workable alternative, especially if Oracle on RDS were required.

## Sources

- AWS documentation: Amazon RDS concepts, What is Amazon DynamoDB?, Elastic Beanstalk FAQs
- Microsoft Learn: Azure Cosmos DB global distribution, Azure App Service overview, DoD in Azure Government
