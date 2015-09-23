# Review Walkthrough

## Intro

This is a massive lab. You won't be able to review all of it in a reasonable amount of time. Instead, focus on getting the `listing` specs to pass. 

## Context

This lab has four main learning-topics.

1. We can validate instances of our models before saving them to the database. 
2. We can use callbacks to hook into moments in time of the life-cycle of our application.
3. Even though we're using ActiveRecord, we can define our own instance and class methods to return different objects and values based on certain parameters. 
4. We can use ActiveRecord to create more complex associations

+ For today's review, we're going to focus on topics 1-3.
+ We'll demo using the `listing` model - later, you an apply these ideas to the other failing tests.

## Setup

Run `rspec`. Tons of failing tests - demo how to run just the `listing_spec` file. Remind students that they don't always have to solve these tests in order.

We'll focus on the listing spec - run `rspec spec/models/listing_spec.rb ` to see our failures. 

## Adding Some Validations

1. 
