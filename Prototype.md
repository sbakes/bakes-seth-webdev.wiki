# User Relations

   The user to user relations consist of commenting on articles. User can see comments from other users on the same article. 

# User Domain Relations

    Users interact with the domain by building their profile specifications. Users select which countires they want their news to focus on, they select the languages they can read in, and they select their category preference. These preferences are saved to the users document in the Mongo datbase and used to determine which queries to send to the news API for sources. These sources gathered are then used to determine which queries to send to the API for querying articles. Users also interact with the domain when they leave comments, which are saved to the comment thread but referenced using the authorId field. 