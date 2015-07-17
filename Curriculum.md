#### Week 1 - Ruby

The first three days of this week cover the basics of procedural programming and data structures in Ruby, and are more in-depth discussions of what the students practiced in the [prework](http://tiyd-rails-2015-08.github.io/before/exercises.html).  It always appears in the first day that they're bored and you're going to slowly, but stay strong.  As long as students proceed to Hard and Nightmare modes when they finish Normal mode of the first assignment, they'll have plenty to do, and reality sets in in day 2 and they realize that they don't just GET everything.  Day 4 starts Classes, which they didn't cover in prework.

Day 1: Control Flow and Variables

* Challenge: None.
* Problem-of-the-Day: None.
* Assignment: [Input Statistics](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/input_statistics)

Day 2: Methods and Arrays

* Challenge: None.
* Problem-of-the-Day: [12 Days of Christmas](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/twelve_days_of_christmas)
* Assignment: [Number Guessing Game](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/number_guessing)

Day 3: Hashes and Nested Data Structures

* Challenge: None.
* Problem-of-the-Day: [Phone Numbers](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/phone_numbers)
* Assignment: [Blackjack Advisor](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/blackjack_advisor)

Day 4: Classes (and the Object Reveal)

* Challenge: None.
* Problem-of-the-Day: [Albums and Artists](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/albums_and_artists)

Weekend Assignment: [Currency Converter](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/currency_converter)


#### Week 2 - OOP and Testing

In week 2 I have one extended assignment (Battleship) for the first three nights.  It has enough complexity that it can keep them busy, and the OO concepts escalate the further they go.  This leads to a natural discussion of composition after night 1, enumerable after night 2, and bigger-picture design principles after night 3.

I've also written the entire test suite in advance, and this is their first exposure to testing.  The assignment is "complete" when they make all the tests pass; at that point, they have a working Battleship game.  They start to get an appreciation for what tests accomplish, and then we're ready to jump into TDD on the last day of the week.

Day 1: Inheritance and Testing

* Challenge: None.
* Problem-of-the-Day: [Vehicle Inheritance](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/vehicle_inheritance)
* Assignment: [Battleship](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/battleship)

Day 2: Composition and Modules

* Challenge: None.
* Problem-of-the-Day: [Vehicle Modules](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/vehicle_modules) and [Vehicle Composition](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/vehicle_composition) - MULTI-PART
* Assignment: [Battleship](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/battleship)

Day 3: Regex, Enumerable, and Blocks

* Challenge: None.
* Problem-of-the-Day: [Find Names](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/find_names)
* Assignment: [Battleship](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/battleship)

Day 4: Test Driven Development

* Challenge: None.
* Problem-of-the-Day: [Odd Array with TDD](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/odd_array_with_tdd)

Weekend Assignment: [Employee Reviews](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/employee_reviews)


#### Week 3 - Databases and Rails Models

The title of this week is a bit of a misnomer.  We never talk about the word "Rails" the whole time.  We do, however, start working with ActiveRecord as a solo gem, both for migrations and for models.  We also spend a whole day on pure SQL, just running through a few series of increasingly complex queries.

My first time teaching Rails, I introduced Rails through views, then controllers.  This curriculum is the opposite approach (models, then controllers, then views), and I think it's much better this way.  Testing momentum also keeps up because it's easier to grok unit tests in isolation than it is to get controller tests as part of the Rails "labyrinth."

Day 1: Databases and Migrations

* Challenge: [if (Fizzbuzz)](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/if_challenge.rb)
* Problem-of-the-Day: [Phone Numbers Data Structure](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/phone_numbers_data_structure)
* Assignment: [Time Entry Data Structure](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/time_entry_data_structure)

Day 2: SQL

* Challenge: [String Split](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/string_split_challenge.rb)
* Problem-of-the-Day: [Phone Numbers SQL](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/phone_numbers_sql) - MULTI-PART
* Assignment: [Time Entry SQL Practice](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/time_entry_sql_practice)

Day 3: ActiveRecord and Unit Testing

* Challenge: [Arrays and Hashes](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/array_and_hash_challenge.rb)
* Problem-of-the-Day: [Phone Numbers Active Record](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/phone_numbers_active_record)
* Assignment: [Employee Reviews with Database](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/employee_reviews_with_db)

Day 4: Associations and Validations

* Challenge: [Classes](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/classes_challenge.rb)
* Problem-of-the-Day: [Phone Numbers Validations](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/phone_numbers_validations)

Weekend Assignment: [Legacy Associations and Validations](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/legacy_associations_and_validations)


#### Week 4 - APIs and Rails Controllers

Still no HTML!  Week 4 introduces controllers strictly through APIs.  We do type the command `rails new` this week, but it's only for serving up and consuming APIs.  Don't get twitchy; stay the course.  HTML next week.

The early focus on APIs has been a big hit with students and our Employer Advisory Board.  It's the way the world is going, so I'm quite happy to make a fuss about them before we even get to the true front end.

It's also worth noting that this weekend assignment is the first truly open-ended assignment.  They are asked to consume two public APIs, merge the data together in a novel way, and serve up their own API.  I don't like to do open-ended assignments before this point, but this one has been really well received, so it seems like the right time.

Day 1: The Web and APIs

* Challenge: [Inheritance](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/inheritance_challenge.rb)
* Problem-of-the-Day: [Employees and Departments API](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/employee_and_department_api)
* Assignment: [Weather Report](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/weather_report)

Day 2: HTML Verbs and `rails new`

* Challenge: [Composition](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/composition_challenge.rb)
* Problem-of-the-Day: [Invent a Folder Structure](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/folder_structure)
* Assignment: [Create a Voting API](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/voting_api)

Day 3: The Router and Controllers

* Challenge: [Enumerable](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/enumerable_challenge.rb)
* Problem-of-the-Day: [Model to JSON](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/model_to_json)
* Assignment: [Create a Voting API](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/voting_api)

Day 4: JBuilder and Seeds/Fixtures

* Challenge: [Include](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/include_challenge.rb)
* Problem-of-the-Day: [Assorted JSON](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/assorted_json)

Weekend Assignment: [Build-your-own API](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/build_your_own_api)


#### Week 5 - HTML and Rails Views

This week, the major pieces of Rails all fall into place.  The problems-of-the-day are really useful this week, and the students get into them.  They also make the "reveals" afterwards really big deals.

Scaffold is introduced... and I know that's contentious.  I find that it's good to know about as a reference point, and I make a fuss about students not using it after the first one or two assignments.  In good news, the weekend project asks them to make four scaffold-like controllers, but they're only allowed to generate two scaffolds.  They have to do the other two by hand, and that's been a good exercise to walk them through what's necessary.

Day 1: HTML and CSS

* Challenge: [Discuss: Ruby](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_ruby.md)
* Problem-of-the-Day: [My First Website](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/my_first_website)
* Assignment: [CSS Reverse Engineering](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/css_reverse_engineering)

Day 2: HTML Forms and ERB

* Challenge: [Discuss: HTTP](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_http.md)
* Problem-of-the-Day: [My First ERB](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/my_first_erb)
* Assignment: [Recreate GitHub Profile](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/github_profile)

Day 3: REST and Scaffold

* Challenge: [Rails: Router](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_router.md)
* Problem-of-the-Day: [Albums Resource](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/albums_resource)
* Assignment: [Wallet](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/wallet)

Day 4: Helpers/Partials and Heroku

* Challenge: [Rails: Environments](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_environments.md)
* Problem-of-the-Day: None.

Weekend Assignment: [Health Tracker](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/health_tracker)


#### Week 6 - Rails Features

Side note: Week 6 always seems to be the tired week.  Students are exhausted.  If I were to design a program like this from scratch, I'd probably do five weeks of lecture, then take a week off, then come back for 4 weeks of lecture.  Pushing through it works, but I suspect that recharging batteries would make weeks 6-9 more productive.

The unique part of this week is the weekend project.  This is our first cross-class project, and a pair of Rails students will build an app with a pair of front end students.  We ask them to work together in one codebase (not on two apps connected to an API), which forces more collaboration.  We figure that they have a 50/50 chance of working this way once they're out in the wild.  

We also do NOT lecture the following Monday.  The students have to turn in the weekend assignment before class on Tuesday.  More on that below.

Day 1: The Asset Pipeline, SCSS, and Bootstrap

* Challenge: [Rails: ActiveRecord](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_active_record.md)
* Problem-of-the-Day: None.
* Assignment: [Restaurant Menu](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/restaurant_menu)

Day 2: Session and Authentication

* Challenge: [Rails: `form_for`](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_form_for.md)
* Problem-of-the-Day: [Menu Authentication](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/menu_authentication)
* Assignment: [Gradebook](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/gradebook)

Day 3: Authorization and Integration Tests

* Challenge: [Rails: REST](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_rest.md)
* Problem-of-the-Day: None.
* Assignment: [Gradebook](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/gradebook)

Day 4: Handling Nested Attributes

* Challenge: [Rails: Partials](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_partials.md)
* Problem-of-the-Day: [Mass Grade Assignment](https://github.com/masonfmatthews/rails_assignments/tree/master/exercises/mass_grade_assignment)

Weekend Assignment: [Survey Opossum](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/survey_opossum)


#### Week 7 - JavaScript

As mentioned above, I do NOT lecture the first day of this week.  When working on the cross-class project, there are tons of things that can go wrong and cause strife.  Knowing that they have a day to regroup after a weekend without instructors keeps the in-group tensions down over the weekend.  Monday is also a good opportunity for us as instructors to do a scrum-style retrospective for them to see how it can work.

This week's weekend project is different; there is a Thursday assignment (make AJAX work in legacy code) AND a short weekend assignment.  We get together on Friday morning to review the legacy assignment and kick off the project.

Day 1: (Continuation of Weekend Project)

* Assignment: (Complete [Survey Opossum](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/survey_opossum))

Day 2: JavaScript

* Challenge: [Rails: Helpers](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_helpers.md)
* Problem-of-the-Day: None.
* Assignment: [Add JavaScript](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/add_javascript)

Day 3: jQuery and Unobtrusive JavaScript

* Challenge: [Rails: Session](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_session.md)
* Problem-of-the-Day: None.
* Assignment: [Add jQuery](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/add_jquery)

Day 4: AJAX

* Challenge: [Discuss: Git Messes](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_git_messes.md)
* Problem-of-the-Day: None.
* Assignment: [Auction AJAX](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/auction_ajax)

Weekend Assignment: [Todo App](https://github.com/masonfmatthews/rails_assignments/tree/master/projects/todo_app)

#### Week 8 - Web App Patterns

At this point, I try to introduce students to common web app patterns or problems that they'll experience over and over again.  We work more significantly with legacy code (also a hit with the Employer Advisory Board), and the evening assignment builds on the prior night again and again.

The weekend assignment is their large-team project.  I take the best of the student submissions from the Gradebook assignment (week 6), fork it, add all the students to the repository, and create about 10 GitHub issues on various topics from class.  They are assigned to pairs, then take turns claiming issues.  Pull requests, code review, and merging cascades based on pair completion time.  Check out the weekend assignment link below for more details.

I think this one's very similar to the real world, and the students say they get a lot out of it.

Day 1: Indices, Complexity

* Challenge: [Primes](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/hard_primes_challenge.rb)
* Problem-of-the-Day: None.
* Assignment: [Database Optimizations](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/database_optimizations)

Day 2: Background Processing

* Challenge: [Double Loop](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/double_loop_challenge.rb)
* Problem-of-the-Day: None.
* Assignment: [Data File Import](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/data_file_import)

Day 3: Mailers

* Challenge: [Rails: JavaScript](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_javascript.md)
* Problem-of-the-Day: None.
* Assignment: [Delayed Mailer](https://github.com/masonfmatthews/rails_assignments/tree/master/assignments/delayed_mailer)

Day 4: File Storage and S3

* Challenge: [Rails: jQuery](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/rails_jquery.md)
* Problem-of-the-Day: None.
* Assignment: [Take-a-Ticket: Gradebook](https://github.com/tiyd-rails-2015-05/gradebook_tickets)


#### Week 9 - Web App Patterns

Similar to week 7, I do not lecture on Monday, but use the time to evaluate the weekend project as an entire class.  They've built an app as a large team, and they think they're done.  However, as we review the app in class, there are inevitably many bugs.  We list them out together, then brainstorm how it happened and what we should do, then we set them loose (in whatever team structure they've invented) to complete it Monday afternoon and evening.

I do not treat this week as a review week; we continue to cover new topics.  However, I lighten up the evening assignments and ask them to work through the Ruby Koans over two nights.  I know that some instructors give them out earlier, but there's so much nuance in them that I feel like you need more experience to appreciate them.  They're also a nice breather prior to final projects (and they're fun).

Day 1: (Continuation of Weekend Project)

* Assignment: (Complete [Take-a-Ticket: Gradebook](https://github.com/tiyd-rails-2015-05/gradebook_tickets))

Day 2: oAuth and DevOps

* Challenge: [Discuss: Rails](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_rails.md)
* Problem-of-the-Day: None.
* Assignment: [Ruby Koans](http://rubykoans.com/)

Day 3: d3.js

* Challenge: [Discuss: Supporting Tech](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_supporting_technologies.md)
* Problem-of-the-Day: [d3 Lesson App](https://github.com/tiyd-rails-2015-05/d3_lesson) - MULTI-PART
* Assignment: [Ruby Koans](http://rubykoans.com/)

Day 4: Ruby on Not Rails

* Challenge: [Discuss: Development](https://github.com/masonfmatthews/rails_assignments/blob/master/challenges/discuss_development.md)
* Problem-of-the-Day: None.
* Assignment: Students prepare final project pitches.  Instructor sleeps.
