--------------MCP Servers Behind the Scene-------------------


Real Life Examples - as you have seen that cursor provides you the full work just by the prompt 

1. Kya aapne kabhi socha hai ki kyun na koi premiere pro mai bhi editing kr de 
2. kya aisa koi software hona chahiye jisme aap figma ke aandar prompt dalo aur woh sare ui banade 

> but kyun nahi aur agar future mai aap apna khud ka koi aisa startup build krna chahte ho , toh uss puri kahani ke piche aata hai mcp server 


-------------------Main work Starts here-----------
> LLMs kya hain, basically ek text completion softwares hain ye aapka next work predict kr sakte hain 

> Drawback - Inka drawback hai ki ye baas predict krsakte aur simply say question ka answer de sakte hain 

1. LLM Can do: 
        a. Can do - write an essay 
                    write a query 

        b. Can not do - email this essay 
                        run the query 

??? - toh phir cursor ne kaise kiya , kyunki jab llm email nahi karsakta , query run nahi kar sakta then how ?? 

###1 - sabse phle perplexity ne search internet wala kaam kiya 

>>> Dhyan se dekhna below :- 

Ab ye log kya kar rahe hain jaise Cursor , windsurf etc - MCP Server - toh hai - ab usme tools hain like - 

> Write to file ke liye ek 
> Read from docs ke liye alag tool 
> Read Error from console ke liye alag 

aise hi dheere dheere cursor/etc hame tools ki facility de rahe hain : 

cursor -> MCP Server (Tools) -> write a file , read docs , etc 
                 |
              MongoDB ,etc 

But problem is this ki aap jab AI se baat krte ho toh koi bhi standardized tool nahi hai abhi tak :


> MCP Server - Model , Context , Protocol

MCP ko design kiya anthropic ne aur kahe ye ek standards hain, and at the end chahe aap cursor use kro ya anything sab kuch claude pr hi jarha hai 

lekin kabhi kabhi cursor acha kaam krta hai to kabhi windsurf - ab iske piche difference kya hai ki kisne kitne 
> ache tools banaye hain , woh tools kitne powerful hain , kitna context samaj pa rahe hain 

1st KeyWord:  Model (AI Model)
            Model: Text, Images , Video -[ LLM Models like gpt,etc]

2nd Keyword: Context (most important for any llm )
       
       ye kya karega - check if the error i am getting in this repo is mentioned in any issue or being discussed in slack 

> toh ynha kya hoga ki tumhe customized code likna hoga aur phir usko context dena suru krna hoga kyunki llm nahi janta ki kitne minute aur samay phle github pr kisi repo mai same issue hai , ya phir slack pr bhi manlo same issue 15 sec phle hi discuess hua ho 

*** toh isiko(context) ko bolte hain mcp server - ki haam ek server bana rahe hain jo aapko github repo ka access dega haam ek aur mcp server bana rahe hain jo aapko slack ka access dega 

> toh ye above haam chote chote server bana rahe hain aur you can say tools bana rahe hain 


Context Types: 
             1. tools: fn(functions) - ji haan , aapna fn banao server pr run karo 
             2 Resources : mostly attachments (csv file) - kyunki maanlo aur context dena hai 
             3. sampling: way to query other model - like gemini is good for readme , chatgpt is for text so you can use multi LLMs 
             4. Prompts: jo bhi client ne prompt diya hai unko enhance krna 


> So simply yahi hai aapne tools/ resources aap banate ho mcp server pr , aur apka client usse contact krta hai ai model ke through