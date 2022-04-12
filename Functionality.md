# Functionality 
The Gentle Care website features many different functionalities. Namely, user roles and live search.

## User Roles
The user roles functionality allows the website’s admin to create custom user roles and permissions and assign them to certain users. For instance, managers and staff each have their own user role which allows them different levels of permission over the Gentle Care website. Additionally, a custom role is assigned to clients, that is, individuals or family members of individuals that are customers of Gentle Care. This custom role allows clients to post reviews on the website about their experience at Gentle Care. Conversely, Subscribers, the default role that is assigned to new users and non-customers/staff, can only view public content on the website but they cannot post reviews like clients.

## Live Search
The live search functionality allows users to search for all different types of content on the website and view matches as they type. This is done through the use of the REST API and JSON queries using search keywords. This makes searching for specific content and information easy and efficient.

## Custom Queries
Each custom post type on the Gentle Care Website has its own custom query that is used to display the posts for each post type on the front end.
The Events post type archive page uses a custom query to display only events that are upcoming and not events with dates that have already passed.