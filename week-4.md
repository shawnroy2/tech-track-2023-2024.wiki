# Danny de Vries
Starting off our first class of the week we got a guest lecture from Danny, another teacher at our school HVA. Danny first started off by introducing himself and saying he liked techy stuff and karting. Im not going to explain his whole lifestory that he told us so lets skip to the lecture part. Danny taught us about Async and sync. Async coding was helpful for code where u have alot of tasks or information it needs to run. Async makes it so u dont have to wait as long by simultaniously running different parts of the code. Sync code means an operation will only be done after the previous one is done so u **have** to wait. this isnt necesseraly a bad thing but if u have a long list of tasks it may be annoying for the user because he/she will have to wait a long period of time

# Monday
Oh boy... this is where the real struggles would begin. It was finally time to start actually making something. I didnt know where to begin but i know it was a good start to first implement my data. So i did just that! I fetched a csv online with different stats of players ranging from 1940 till now. This was a bit much so first i made the csv file smaller by selecting only 2012 till 2023 as i wanted to make a datavisualisation about the best running backs within the last decade. 

After this i converted it to a json file and put it into my Svelte boilerplate file so i could start off my coding journey.

<img width="1051" alt="json copde" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/53d034e0-1f81-4abf-b234-9cfacb7e44ac">

# Wednesday
Now it was time for me to actually do something with this data. First i knew i had to make a barchart.  
<img width="395" alt="barchart 1" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/3ebe1975-c421-4208-ac8c-cad231b3abd0">

## My first problem
It worked but the problem was that i wasnt fetching data from my dataset. It was an own made dataset and there were no labels visible.  

<img width="265" alt="problem 1" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/597e9656-62ec-4a5e-873e-94c163617422">

After a while of trial and error i got up the courage to ask my teacher. I asked Vincent "I have a barchart but the problem is that its not really fetching the data how i want to" Vincent explained to me that what i wanted was a function which would filter the data of the players. After we established what we wanted with the help of vincent i created this line right here:

<img width="504" alt="Filter functrion" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/22e9603f-5314-4710-a581-475ef4f47d0b">

Vincent explained to me the importance of creating functions which we could later re-use in our code so i didnt have to write the same function everytime but instead i could create 1 function and recall it whenever i needed it. After this i added some labels and buttons and i eneded up with this.  

<img width="419" alt="barchart labels" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/a8d0c79d-3552-4919-976d-879e171427a2">

# Friday
After this i figured it was time to add a second chart... A donut chart! I now had a working barchart and donut chart. Yay.. only problem was that i realised this was looking like a whole lot of nothing and we were already at the end of week 4... oh no. Another problem was that i wanted my donut chart and barchart to update together showing both stats of the player selected with the click of a button.

<img width="461" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/0f82fe42-8f8c-40bd-829a-905c1efeb15d">

