# Monday
After the weekends of working i asked my teacher Laura how i could fix my previous problem of the barchart and donut chart not updating together. she explained to me that if i wanted to do that it would be best to put the barchart and donutchart in one component. So i did just that!   

<img width="272" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/aaac9297-e045-4988-8874-76c331df3479">  

After a while i couldnt get the donut chart and the barchart to work together still so because of the time i went and i started by first making my barchart how i wanted it to be. U see my inspiration came from a datavisualisation i saw a while ago about Mike evans and i wanted to see how i could make this interactive.  
![image](https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/c3ee0694-d337-4fc9-a93a-216e7a273204)  

So i started by asking my teacher how i could make something like this because i thought it would be to difficult and not possible for me. Vincent told me that it is which started giving me motivation again after i failed with the donut chart. He showed me an online exercise which taught me how to call an img via svelte. First i got the image in. Now i just had to figure out how to place it above the barchart.  

<img width="227" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/0eefbf2a-f395-4a6c-8300-a1dd0ecf4dde">  

I gave the image some styling and made the position obsolute. I also gave the image a z index higher than the chart so they could overlap  
<img width="226" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/94e29e38-3a7d-4632-bd53-e9d12b54d931">
<img width="245" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/22a55584-3056-4a2f-9217-c546f32502e2">
<img width="519" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/84d0b7de-4212-4bc7-b51c-225b67e2223c">    

_Its not perfect but its something._

# Tuesday
To create some clearness i removed the donut chart from my code and changed the barchart so it would be rendered horizontaly on the y axis i also added a flex box to the main and aligned the content to the center with some css. i also removed the labels of the axis since they were hidden behind the image anyways and i found this more aesthetically pleasing.  
<img width="171" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/82a98951-aa0c-4885-b5c8-96bec9d3adbb">
<img width="158" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/229ba2ad-1e31-4185-9ef9-fab65ac26b38">
<img width="389" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/3d648255-cfe8-47a4-bf40-65728496a1de">  

<img width="790" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/276d100e-379e-44b4-98b4-238efaa999f8">  


**There we go!!! finally starting to look like something.**

Now it was time to do some more pretty work. I added an animation to my code  

<img width="504" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/07c24990-fc51-43a4-a2fe-005612a4dd33">

A new problem occured, When i would change players the bars from the barchart wouldnt stay the same width and they would overlap eachother  
<img width="386" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/f8a2ed6f-4474-4108-a1cb-21548e318aa6">
<img width="339" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/36ccc0e4-c3e3-4208-b562-a2285b621636">  

Finally after a lot and i mean **ALOT** of troubleshooting i finally fixed the problem.  

<img width="708" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/d9e12451-25ea-44ce-8554-aac694573406"> 

# Thursday

After this i went back to my initial idea of wanting to add a donut chart. I started by making a dropdown menu where u could select the donut chart  
<img width="329" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/957936e8-2f96-4bcb-b6f0-a74061bb1bd4">
<img width="328" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/545ef78e-45f6-404f-a55e-2cfe0de75c7d">  

I created a function where the donut chart was being drawn  
<img width="420" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/5f210d1a-30f8-4699-93a3-2ef3b406a313">
  
Then i added a legend and a title  
<img width="365" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/257b50da-dbd3-4e75-9cc2-f1fdaeefceaa">
<img width="272" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/efa8e6dd-bda5-402b-851b-c607dc7b709e">
<img width="274" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/98aa904b-cbe8-4a1a-8dc0-713c3644db83">  

Again its not perfect but its something. Atleast the donut chart functions and updates now after selecting the player so i was more than happy.

Sadly a new problem occured which i wasnt able to fix... You see after i would go back from the donut chart to the barchart the barchart wouldnt show up its only when i refreshed the page that the barchart would show up again. I tried everything from changing the updatechart function to changing the lifecycle hook of my code with afterupdate here's a few things i tried and none of them worked.  

<img width="395" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/155a878a-8d4a-4f45-b2bc-c2d67ddbefcc">

I added console logs to my code to see what was happening. I saw its creating donut charts even when im still in the barchart section.   
<img width="1191" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/1905428d-ba62-4835-8e4a-63409e28fbae">  

I tried making it so the donut charts are only being made when selected thinking it might be a rendering issue. But still no luck sadly  
<img width="324" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/55131a21-0acd-4edf-963a-9071d8f80872">
  
After this i tried adding an async function to changeplayer and i removed the createdonutchart call in the afterupdate hook so it would only create the donut chart when the user selects it. i also added logs to see what was happening again.  
<img width="328" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/853dbe86-9a42-4b70-98da-64e983b76b86">  
  
Its now only creating the donut chart when the player selects it but the problem of the barchart not showing up still consists eventhough it says chart updated in the console logs :(  
<img width="477" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/e7fa4f24-094c-4e82-a73d-444d1b04f876">
<img width="484" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/82c0884f-665d-4a11-8721-e626f37a716b">  

After this i tried putting the donut chart and barchart in different component but that was also a waste of time and didnt work. After a while i felt demotivated again and i just gave up trying to fix it considering 4-5 hours had gone past already and timing wasn't really on my side.
  
  
# Friday 
Friday i continued with the styling. I now basically had a working barchart and donut chart and i wanted to make the colors fit the selected players so i started my day off by doing just that. I created a function with an array of the players and the fitting colors which would get called when u select the player with a button.  
It worked but another problem came... the bars would start overlapping again...........  
<img width="434" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/ed9c0963-c786-4bf9-bef6-b44b6065b414">
<img width="477" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/1578ff21-0170-4f1e-be5f-da5d4d55a289">  

I simplified the function array and changed the width and padding of the bars so they would stop overlapping luckily this worked  

<img width="267" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/7ab7a098-f0dd-4755-b90f-753c6f452f68">
<img width="326" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/022b2e28-34a8-49eb-8501-0cd52736f6a5">
<img width="387" alt="image" src="https://github.com/shawnroy2/tech-track-2023-2024/assets/27526178/e618a92a-9e2e-4c38-baaa-dffb048792a1">  






























