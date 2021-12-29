# 1. Heroku Link 
[okSign](https://oksign-kelseysry.herokuapp.com/login)

# 2. User
- a user can login or signup 
- demo user can be used for quick access to the website 
- the website cannot be accessed unless logged in

# 3. Conversation 
- if matched, a user can send a message to another user. 
- Messages have full CRUD -> a message can be created, read, edited, and deleted. 

# 4. Personality Questions 
- users can answer questions regarding their personality. Each question is formatted to ask a user about their own personality as well as what they want their desired partner to answer. For example, a user can be asked: 

  * Choose the better romantic activity
    - Kissing in Paris
    - Kissing in a tent, in the woods?
  * Answer you'll accept?
    - Kissing in Paris
    - Kissing in a tent, in the woods?
- users will be recommended matches in the discover page if at least 6/10 questions match what a user filled in for the "answer you'll accept" part of each question. 

- Questions have 3 CRUD -> a question can be read and edited. I have seeded the questions in the backend so users will not have the ability to create new questions. This design structure follows okCupid question format. Users are not allowed to create new questions; they can only edit their previous answers and read their answers. By not allowing users to create their own questions, there will be a more accurate system of how to match users based on their answers. 

# 5. Match Percentage 
- Each question is worth 1 point. For every question a potential match answers, that is the same as the answer that a current user put for "answers you'll accept," that potential match will appear on the user's discover page if 6/10 questions are matched. 

# 6. Horscope Match Percentage 
- I hardcoded the match percentages and relationship descriptions for all the different horoscope combinations from this [astrology website](https://www.astrology-zodiac-signs.com/compatibility/aries/). When a user fills out their profile, they will be asked for their horoscope sign. On the discover page, a user can look at all the potential horoscope matches and the corresponding love compatibility percentage between their sign and the other user's sign.

# 7. Browse Users by Location 
- Google Maps API will be implemented in order to pinpoint a user's location. 

# 8. Search 
- Users can search for other users by location, gender (women or men), and horoscope. 

# 9. Audio player 
- Users can upload audio recordings to answer a question on their profile for potential matches to see. 