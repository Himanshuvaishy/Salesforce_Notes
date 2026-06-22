```java

🎤 1. Difference Between SOQL and SOSL
✅ Perfect Answer

“SOQL stands for Salesforce Object Query Language and is used to retrieve structured data from a single object at a time. It also supports relationship queries to fetch related object data and returns results in the form of a list of records.
SOSL stands for Salesforce Object Search Language and is used for text-based search across multiple objects simultaneously. It returns data in the form of a list of lists of records. SOQL is used when we know which object to query, whereas SOSL is used for global search scenarios.”

🎤 2. What are Governor Limits in SOQL?
✅ Perfect Answer

“Governor limits are restrictions enforced by Salesforce to control resource usage in a multi-tenant environment. They ensure that no single transaction consumes excessive resources. In SOQL, we can execute a maximum of 100 queries per transaction in a synchronous context. These limits are important to maintain system performance and prevent resource overuse.”

🎤 3. Why should we avoid SOQL inside loops?
✅ Perfect Answer

“We should avoid SOQL inside loops because it can quickly exceed the governor limit of 100 SOQL queries per transaction. If a loop executes a query multiple times, it may lead to a runtime exception. To prevent this, we use bulkification by querying data once outside the loop and using collections like Set and Map to process records efficiently. This improves performance and ensures the code works for bulk data.”
