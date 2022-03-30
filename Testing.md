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

How to generate a system test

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

## Issues Encountered
Since the docker container is dynamic, after rebuilding a new container, running tests in interactive mode will sometimes not recognize new changes added within that instance the first time.

In this case, you must exit interactive mode (ensure the container is still running) and run tests from the command line using this command:
`docker-compose exec web rails test`

After this, you should see your test changes applied and can now run commands regularly in interactive mode

### Developing and debugging within the docker container

Developing or debugging code inside Docker containers using the terminal can be tricky and time consuming. Also, if the container is deleted you will lose your changes and manually applying changes locally can cause inconsistency. A solution for this can be to use Visual Studio Code’s Remote Containers extension. VS Code will apply and track your changes (if you also have the Github extension) as you save your files through the IDE text editor.

Article on the setup:

[https://www.cloudsavvyit.com/12837/how-to-edit-code-in-docker-containers-with-visual-studio-code/#:~:text=Navigate to the directory you,a working directory bind mount](https://www.cloudsavvyit.com/12837/how-to-edit-code-in-docker-containers-with-visual-studio-code/#:~:text=Navigate%20to%20the%20directory%20you,a%20working%20directory%20bind%20mount).