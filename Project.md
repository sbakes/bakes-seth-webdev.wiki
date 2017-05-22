Problem Statement: Too many news sources online, and while many news aggregators exist they all serve certain niches. I.E news.ycombinator or militarynews.com. 

Solution:

All Inclusive News Aggregator
----------------------
User
----
Users: Admin, User

Every user will have a profile, including favorite categories and any bookmarked news stories. The main functionality for the user is really to apply certain flags / sorting priorities to the large database of articles. So for a example a user can say use a combination of queries to find a story from an american newspaper with donald trump in the title, and that is all the user will be shown. 

Other user functionalities include favorite (bookmarking) articles for easy reference and setting favorite categories or authors. These will have a special color when shown on the list (may make this an option rather than a strict requirement).  It will also default the user to their favorite categories.

The User will be able too:
  Search for news articles
  Manage their profile
  View their bookmarked articles
  Sort / query for certain articles
  Submit News Articles

Back End
---------
News Articles will be collected from a number of different news sources using the newspaper api, https://newsapi.org/, (although I may change this if I find a better one). The articles will be collected with the relevant data and then parsed into a format appropriate for our database. 

DB
---
To support the database we will have a number of different tables, including:
* -user-profiles
1. - PK:email
2. - FK:Favorite Articles
3. - FK:Favorite Authors
4. - FK:Favorite Category
5. - Name
* -categories
1. - Name
2. - PK:category-id
* -authors
1. - Name
2. - PK:Author-id
3. - FK:Host News Source
* -news-sources:
1. - Name
2. - PK:Source-id
3. - Host Country
* -country:
1. - PK:Name




