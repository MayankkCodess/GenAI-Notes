----------------------Embeddings------------------------

> so hum kya karte hain {text} ko process karwate hain kisi -> embeddings algorithms ( ab ye embeddings algorithms appko knha se milega - langchain isko support krta hai woh appko uske )


1. text -> embeddings algorithmn -> embeddings
2. Embedding -> [0.8 , .71 , 0.3...] , Array between -1 & 1 
3. Each number is a score on relevancy scale 

> Example : Is the text about youtube 
            Is it about coding.. 
            yani ki ye check krke internet pr available cheezo mai se kya ye kisse relevant hai , ye sab algorithmns mein define hota hai - 

> Ab ye jo vectors hain inprr aapko kuch computation krni hoti hai - so phla question toh ye hai ki inhe store knha krna hai aur dusra in pr computation ho payega kya - 


> Problem -> where to store these embeddings
    |-> Vectore Store (database for embeddings)
        -> Calculation on Embeddings (means relevancy pata krna )

so ye(vectorDB) do kaam krte hain embeddings ko store aur un prr calcuation bhi - nahi toh mujhe khud krni hoti like using numpy , pandas ,etc:


> Full Flow - 

1. Take Question/Query from user & convert into embeddings using same embedding model 
2. Find most relevant embedding in DB 
3. Question/Query + Relative Chunk -> ChatGPT 


>LangChain gives us tool to handle this in an easier way with multiple languages such as python or javascript 



