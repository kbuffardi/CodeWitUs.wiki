# Navigating through Code w/us

******Documentation is in progress******

Most Files in the Root Directory are for CI/CD 

examples: 

(files have links attached)

- [Dockerfile](https://github.com/kbuffardi/CodeWitUs/blob/primary/Dockerfile) - **/Dockerfile**
- [Docker-compose.yml](https://github.com/kbuffardi/CodeWitUs/blob/primary/docker-compose.yml) **- /docker-compose.yaml**
- [entrypoint.sh](https://github.com/kbuffardi/CodeWitUs/blob/primary/entrypoint.sh) - **/entrypoint.sh**
- [tabularasa.sh](https://github.com/kbuffardi/CodeWitUs/blob/primary/tabularasa.sh) - script for removing db backup and moves existing **/[tabularasa.sh](https://github.com/ihernandez4466/CodeWitUs/blob/primary/tabularasa.sh)**

Project details

- [Gemfile](https://github.com/kbuffardi/CodeWitUs/blob/primary/Gemfile) - contains projects gems **- /Gemfile**
- [package.json](https://github.com/kbuffardi/CodeWitUs/blob/primary/Gemfile) - contains dependencies - **/package.json**

### Database

- **[db/migrate](https://github.com/kbuffardi/CodeWitUs/tree/primary/db/migrate)** - contains migration files that describe the data structure of a database tables
- [db/schema.rb](https://github.com/kbuffardi/CodeWitUs/blob/primary/db/schema.rb) - where the database schema is defined
- [db/seeds.rb](https://github.com/kbuffardi/CodeWitUs/blob/primary/db/seeds.rb) - initial database data
    
    Interests that still do not have at least one video/tutorial
    
    - Interdisciplinary
    - Fashion & Cosmetics
    - Arts & Crafts
    - Reading
    - Relaxation
    - Travel
    - Animals

### Routes

- routes.rb contains the application’s route **- /config/routes.rb**
    
    ```ruby
    #code w/us 
    get "video/home" => "video#home”
    #example of different syntax equivalent route
    get "video/home", to: "video#home"
    ```
    
    - “video/home” is the HTTP URL path
    - “video#home” is the controller action so the request is dispatched to the video controller’s home action
    - Ruby on Rails Documentation on routing: [https://guides.rubyonrails.org/routing.html](https://guides.rubyonrails.org/routing.html)
    
    ### Controllers
    
    Application Controller - /app/controllers/application_controller.rb
    
    - View for controller - **/app/views/static/index.html.erb**
    - Test for controller - **/test/controllers/application_controller**
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | / | application#home | applications landing page |
    
    Api Controller - **/app/controllers/api_controller.rb**
    
    - Test for controller - /test/controllers/api_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /interest | api#getInterest | Get videos and concepts related to this interest |
    | POST | /newinterest | api#newInterest |  |
    | POST | /clearinterest | api#clearInterest |  |
    | POST | /insertinterest | api#interestConcept |  |
    | POST | /userList | api#getUser |  |
    | POST | /updateRole | api#accessUser |  |
    | POST | /newAlert | api#newAlert |  |
    | POST | /editAlert | api#editAlert |  |
    | POST | /newVideo | api#newVideo |  |
    | POST | /like | api#like |  |
    
    Creator Controller - **/app/controllers/creator_controller.rb**
    
    - Test for controller - /test/controllers/manage_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /with/:userid | creator#profile |  |
    | GET | /creator/add | creator#add |  |
    | GET | /creater/alert | creator#editalert |  |
    | POST | /creater/add | creator#addTutorial |  |
    
    Manage Controller - **/app/controllers/manage_controller.rb**
    
    - Test for controller - /test/controllers/manage_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /manage | manage#home |  |
    
    Sessions Controller - **/app/controllers/sessions_controllers.rb**
    
    - Test for controller - /test/controllers/sessions_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /auth/:provider/callback | sessions#omniauth |  |
    
    User Controller - **/app/controllers/user_controllers.rb**
    
    - Test for controller - /test/controllers/user_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /login | user#login |  |
    | POST | /user/register | user#register |  |
    | GET | /home | user#error |  |
    | GET | /logout | user#logout |  |
    | GET | /userError | user#userError |  |
    
    Video Controller - **/app/controllers/video_controller.rb**
    
    - Test for controller - /test/controllers/video_controller_test.rb
    
    | HTTP Verb | Path | Controller#Action | Purpose |
    | --- | --- | --- | --- |
    | GET | /video/home | video#home |  |
    | GET | /tutorials | video#list |  |
