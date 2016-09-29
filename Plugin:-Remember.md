The Remember plugin lets Igor remember interesting links and images for you.

This requires DynamoDB. That means you will need to create a DynamoDB table (I recommend going with the minimum 1 read and 1 write capacity, and only increase this if you find it necessary). You will also need to ensure that the Role you gave your Igor Lambda function has read and write access to this table.

The primary key for the table needs to be **name**.

# Commands

* remember [name] [url]: Stores the url under the provided name
* show [name]: Shows the url connected to the provided name
* show all: Shows a list of all saved names
* forget [name]: Lets you delete a url - Admin only

# Configuration

* dynamodb: The name of the DynamoDB table
* admins: A list of usernames or IDs that are allowed to remove stored urls
* blacklist: A list of usernames or IDs that are not allowed to store urls