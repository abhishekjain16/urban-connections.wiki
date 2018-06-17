## Project Description: 
### Problem Statement:
For any City, big or small, it is always difficult to know about the various businesses/services running in the neighborhood. Knowing the businesses is one thing and getting a trustworthy and Quality of Service is another. How to tackle this situation? For a person who is new to the locality this is always a daunting task and even for people residing for several years this is always challenging. So the solution to this problem should be able to guide people to various businesses and services provided in the vicinity with a way to distinguish between the quality of work provided by them as well as how much the service would charge them. 

### Proposed Solution:
The most logical solution to the above problem statement would be to provide a platform where various users can search for the services provided to them in the vicinity of their neighborhood or any geographical area. Just providing them listing and search facility won’t solve the problem. The solution would also include the rating and review systems for various businesses. It would be a forum where people can share their past experiences, rate the services, discuss with the owners and even give out some testimonials. This platform could be in a form of a website or a mobile app. Here we are going with the web application which is always easier to access by anyone.

### High-level Description:
The solution to the above problem is a web application which can be used by various users to accomplish various goals. There would be four users for the application namely, Customers, Business-owners, staff and the admin. They would be interacting with many domain objects such as orders, reviews, services, address, etc.
The general sequence would be, the first admin would create various businesses on the application which could be searched by the end users. If any business is claimed, it would require approval from the admin. Admin is also responsible for assigning various roles in the application portal.
End users could be anonymous who can only search for things but won’t have other privileges. The registered users/Customers would be able to place orders, give our ratings and post reviews.
The business owners would be able to claim their business (which would require admin’s approval), create new tasks and assign tasks to their staff. They can also reply to their customers through a common forum. 
The staff would have their tasks in to do lists, they may mark them as done or not done. They can also search and post.

### API USED:
“Yelp API” would be used to import the data about various businesses present in any geographical area. It would also provide the rating functionality to the application. API would be providing data in JSON format which would be used according to the functionality desired in the application.
