# mongodb_badge_basics
HHA 504 asyn assignment Module 8

1. One or two key differences that stood out to you between relational databases (e.g., MySQL) and non-relational/document databases (e.g., MongoDB).
- The biggest difference that stood out to me was the schema flexibility. MySQL has more of a rigid and pre-determined/fixed schema. Meanwhile, MongoDB doesn't have a set-schema and gives users the freedom to create varying fields and structures; this is more ideal for complex data that is continually changing/evolving. MongoDB allows more complex relationships to be defined between the data as well (e.g. one-to-many, many-to-many, etc.)


2. One healthcare-specific scenario where using a non-SQL database like MongoDB would be appropriate, and why.
- Patient data that comes from a wearable device would benefit from MongoDB. The flexible schema is ideal for diverse data - wearable devices continue to have software updates and functions which would need for the database to also be flexible in tracking new information. With MySQL, creating new schemas would be more complex and affect the existing data. MongoDB would be more high-scale.