# Testing
***********Documentation is in progress***********

Ruby on Rails Test Documentation: [https://guides.rubyonrails.org/v5.1/testing.html](https://guides.rubyonrails.org/v5.1/testing.html)

## Running Tests

How to run all tests

`rails test`

How to run tests in a specific file (ex. want to test a specific controller)

`rails test <filepath>`

How to run a test in a specific file

`rails test <filepath>:<linenumberoftest>`

How to run a systems test

`rails g system_test <filepath>`

## Writing Tests

### Generating Tests

How to generate a unit test

- Unit Tests are automatically generated when controllers are generated with the file format **/test/fixtures/<controllerName>_test.rb**

How to generate a system test ****

`rails generate system_test <testName>`

which will create a skeleton file in your fixtures folder called <testName>_test.rb

**What is a system test?** 

System tests allow test user interactions with your application, running tests in either a real or a headless browser. System tests use Capybara.

### Dummy Database Data Files - **[/test/fixtures](https://github.com/kbuffardi/CodeWitUs/tree/primary/test/fixtures)**

- In cases where tests use queries, it will pull from the data defined by .yml files in the **/test/fixtures** folder
    
    Example:
    
    As defined in the database schema: [https://github.com/kbuffardi/CodeWitUs/blob/primary/db/schema.rb](https://github.com/kbuffardi/CodeWitUs/blob/primary/db/schema.rb)
    
    the likes table contains these attributes
    
    ```ruby
    create_table "likes", force: :cascade do |t|
        t.integer "user_id"
        t.integer "video_id"
        t.datetime "created_at", precision: 6, null: false
        t.datetime "updated_at", precision: 6, null: false
      end
    ```
    
    Therefore, in our [/text/fixtures/likes.yml](https://github.com/kbuffardi/CodeWitUs/blob/primary/test/fixtures/likes.yml) file we will define dummy data
    
    ```ruby
    one:
      user_id: 1
      video_id: 1
    	#created_at and updated_at are automatically populated/updated
    	#when you create or update a model instance
    
    two:
      user_id: 2
      video_id: 2
    ```
    
    Now, we could theoretically create a test that can query or manipulated these dummy records using any CRUD (**C**reate, **R**ead, **U**pdate, and **D**elete) methods
