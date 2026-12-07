# ask-the-truck

## How it works
1. When I type a question and click the ask the vegan master button, my question is sent by my website to gemini from inside a proxy.
2. once gemini answers my question, the proxy sends the answer back to my website for me to read. 
3. This allows me to get answers without sharing my secret key.
4. Storing my key on render allows my key to remain secret I am the only one who can access it.


## Where the key is
To keep my key secret I stored my api key as an environment variable on render as (GEMINI_API_KEY).
My Key is not visible in the dev tools of my project ASk the truck after asking a question I clicked on chat and there was no key showing.

## Links
- Live site: https://paulettedejesus.github.io/ask-the-truck/
- proxy-key: https://proxy-key-e58n.onrender.com/