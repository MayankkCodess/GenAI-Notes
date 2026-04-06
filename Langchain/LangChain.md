-------------------------Langchain Intro--------------------------

> Langchain 

1. langchain aapko bata sakta hai ki kis tarah se jo ye large language models hain chahe gemini ho , ya chatgpt ho , unko app kaise furthur next super power deke use kr sakte ho 

2. langchain is a framework for developing applications powered by LLMs. 

3. Problem - har cheez/ work ke liye tum llm use karsakte ho but jo llms kisi specific purpose ke liye banane hote hain / unke kisi specific work ka context provide kranan hota hai - isme haam data train krte hain - for eg maine tumhe/llm ko ek project diya aur bolu ke iss project ke context pr har interview lo then it is not possible - but possible ho sakta hai langchain ko use krke 

4. MMM IMP thing - Give Context to AI - [Ai needs context]

5. Another benefit of langchain is - you can use multi LLM in you application / Apps . 

> What is it Langchain

Lets take an example of PDF Summarizer:

Problem: 
        1. Now suppose meri ek video 2 hr long hai - aur uski jo transcript bani hai woh 2mb ki hai - and now behalf of video user question krta hai 

Every Request -> Question + Docs -> High Token -> More Bill $ 

toh dekho ynha kitna jaada bil generate krdoge tum 

Solution: 

        1. now think ab mera question keval docs ke ek particular part se hai toh kya ho agar mai kisi tarah ye particular question relevant part extract krlu aur pura docs ki jagah keval woh small part ki bheju question ke sath 

> so take text -> break into chunks 
> summarize each chunk 
> find the most relevant chunk to question 
> send chunk + question to LLM (chatgpt , gemini) , etc. 


