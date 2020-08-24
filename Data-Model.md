## Access patterns
These are the basic access patterns I've assumed at a high level for the CMS. I've left out specific content API calls for the time being. 

| id | Access Patterns | Query Conditions | Notes |
| ---|-----------------|-------------------| --- |
| 1 | Look up tenant specific content by slug and language | Partition Key = {tenant id}. <br> Sort Key = {ContentTypeName}#{Slug}#{Language} | |
| 2 | Look up tenant specific content by slug | Partition Key = {tenant id}. <br> Sort Key = {ContentTypeName}#{Slug} | |
| 3 | Get all tenant specific content by content type | Partition Key = {tenant id}. <br> Sort Key = {ContentTypeName} | |
| 4 | Get all tenant content to be future published | Partition Key = {tenant id}. <br> Sort Key = {publishedOn} | Likely a GSI based on attribute |
| 5 | Get all tenant content that is soon to be unpublished | Partition Key = {tenant id}. <br> Sort Key = {availableUntil} | Likely a GSI based on attribute |
| 6 | Get all tenant content that has recently been created or updated | Partition Key = {tenant id}. <br> Sort Key = {createdOn} AND/OR {updatedAt} | Likely a GSI based on attribute |
| 7 | Get all tenant content that hasn't been updated in a while | Partition Key = {tenant id}. <br> Sort Key = {updatedAt} | Likely a GSI based on attribute |
| 8 | Look up tenant settings | Partition Key = {tenant id}. <br> Sort Key = "SETTINGS" | |
| 9 | Get all tenant sites | Sort Key = #SETTINGS | |
| 10 | Look up tenant specific content type | Partition Key = {tenant id}. <br> Sort Key = CONTENTTYPE#{uuid} | |
| 11 | Get all tenant created content types | Partition Key = {tenant id}. <br> Sort Key = CONTENTTYPE | |
| 12 | Get all available content blocks | Partition Key = {tenant id}. <br> Sort Key = CONTENTTYPE#{uuid} | |


## Table Model 

| Primary/Secondary Key | Attributes | Notes |
| ----- | ---- | --- |
| **#{tenant id}**#{ContentTypeName}#{Slug}#{Language} | title, description, content, publishedOn, AvailableUntil, createdOn, updatedAt, author, version | Versioning might need to be part of the primary key |
| **#{tenant id}**#SETTINGS | Name, url, default language, config (SEO, SM, available languages, etc) |  |
| **#{tenant id}**#CONTENTTYPE#{uuid} | title, structure, createdOn, updatedAt, author, version | Versioning might need to be part of the primary key |
| **#{tenant id}**#CONTENTBLOCK#{uuid} | title, config | Versioning might need to be part of the primary key, the "universal" tenant id will be `00000000-0000-0000-0000-000000000000` |

