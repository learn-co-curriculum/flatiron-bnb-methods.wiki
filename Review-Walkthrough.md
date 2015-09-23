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

1. We can see we've got some passing tests and some failing. The first six failures all deal with making sure that a listing is invalid without certain properties. 
2. *ASKQUESION* Why is it important to validate our data before we save it?
  + We make sure all of our instances are sensible
  + It avoids errors in the future. For example, having a listing without a neighborhood would cause an error if we called `listing.neighborhood.name`
   *IFTHEYASK* But why can't we just validate this client-side by making these required fields on our form?
  + Client-side validations are unreliable if used on their own.
3. Demo validating the presence of an address with `validates :address, presence: true`. Run `rspec` again to see another passing test.
4. When these validations fail, a new error will be added into an `errors` object associated with the Listing. *ASKQUESTION* - why is it important to store these errors?
 + Helpful log for the programmer
 + We can display them back to the user
5. Let students know they may see `validates_presence_of :address`, but that it's deprecated and they shouldn't use it
6. We can validate our other attributes for presence on a single line: `validates :address, :listing_type, :title, :description, :price, :neighborhood, presence: true`. This will check for presence of all of these attributes before saving to our database.

## Callbacks

1. Validations are an example of a callback - this check will run before save and prevent the object from being saved if it's not valid. 
2. Callbacks, or hooks, let us hook into a certain moment in time to run methods. 
3. *ASKQUESTION* What's an example of a callback method we've all used? HINT: it runs everytime you make a new object. YEP - `initialize` is a callback - it runs every time the `.new` method is called.
4. When a new listing is created, the user who created it should have their `host` property updated to `true`. When do we want that to happen? After the listing is saved. Why after? Because then we know it's valid. 
5. Callback methods like this should be private - we don't want to access this anywhere else in our application.

```ruby

after_save :update_host

  private

  def update_host
    self.host.update(host: true)
  end
```

6. We can hook into other moments in time as well. Before we destroy an object, we should change a host's status to `false` if they don'v have any more listings. 

```ruby

after_save :update_host
after_destroy :remove_host

  private

  def update_host
    self.host.update(host: true)
  end

  def remove_host
    if self.host.listings.empty?
      self.host.update(host: false)
    end
  end
```
Point students to the [Callback Documentation](http://apidock.com/rails/ActiveRecord/Callbacks/) for more info. 

## Instance Methods

For the last test in the listing spec, we need to add a method called `average_review_rating` that returns the average rating for all of the reviews.

1. *ASKQUESTION* - Why would we want to do this?
  + It would be nice to include that information in our view, and having the method will read much nicer than writing out that logic elsewhere.
 + "Fat Models/Skinny Controllers"

2. *ASKQUESTION* Should this method be public or private?
  + We want to access it in our views and controllers, so let's make it public. 

3. The method just needs to return the average rating for all of the reviews. How you solve it is not as important as the concept of having this method, but here's a neat way to do it using [ActiveRecord Calculations](http://api.rubyonrails.org/classes/ActiveRecord/Calculations.html). 

```ruby
  def average_review_rating
    reviews.average(:rating)
  end
```

All of the listing specs are now passing - awesome! 

## BONUS

+ If there's extra time - demo the complex associations you can setup in the User model. 
+ POTENTIAL RABBIT HOLE: the method `city_openings` was surprisingly complicated to implement. 

