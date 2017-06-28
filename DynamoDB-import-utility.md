Welcome to the aws-dynamodb-import wiki!

This utility can be used to import data from a local mysql schema into DynamoDB.

It creates a DynamoDB table for each of the mysql tables, and imports the data by iterating over the rows.

    processing row #0
    {'country_name': 'India', 'country_id': '1', 'country_code': 'IN'}
    adding item to table: dynamodb.Table(name='country_table')
    processing row #1
    {'country_name': 'United Kingdom', 'country_id': '2', 'country_code': 'UK'}
    adding item to table: dynamodb.Table(name='country_table')

