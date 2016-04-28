# Message Passing
To understand how the extension communicates between the different portions (popup, options, background), we have to understand how message passing works.

### Why Message Passing?
First lets start by talking about why we have to use message passing. The background page is a page that every extension has. Extensions are essentially like web pages and that is why they are developed using HTML, CSS, and JavaScript. The background page has access to the full Chrome API's and therefore can be thought of as like the root of your extension. Now when you have other portions of the extension, like a popup or a content script to change parts of the web page, those parts are running in an unprivileged JavaScript runtime. This means that they do not have full access to the Chrome API's and it also means that they run in a more limited environment to protect the security of your browser.

You might be asking yourself, 'Well how do those portions know what to do then?' This is where message passing comes in! The more limited portions of your extension still have access to some of the Chrome API's but it is much more limited compared to the background page. One of the API's that is available to content scripts and non-background portions of the extension is the `chrome.runtime` API. This API is what allows us to send out messages that we can then let our background page listen for. Lets look at some basic examples to see how this works with the Chrome runtime API.(This page assumes you are familiar with event-driven programming. If you are not, I highly recommend looking into it and getting a basic understanding before continuing with the page).

### How to Pass a Message to Your Background Script
Every extension has a background page, and therefore every extension needs a background.js script. Now let's assume we have an options page (like the one in this repository) and you want to save the options, first we have to tell our background script that we want to save them, and then we let the background script handle the actual saving of the data. Now lets take a look at what we have in our options.js script;

    /* options.js */
    
    var myOptions = { //options };
    chrome.runtime.sendMessage({'message': 'saveOptions', 'options': myOptions}, function(response) {
        // Do something with response here.
        console.log(response.message);
    });

Now lets break down the code that we have above. First we have created a variable to hold our options. I have chosen to store them in an object because using key-value pairs makes the most sense for storing our options. Next we send out a message using the `chrome.runtime` API. The first argument in the `sendMessage()` function is an object that holds the message to be sent. In the documentation this can seem a little vague, and as you can see in the above code, I have not only passed a string, but also an entire object. 

When sending the message, the values always need to be key-value pairs, but they can be anything that you like. Okay so lets take a look at the second part, we now know that we have passed an object that is the message, but now we have an anonymous function that has an argument called response. The parameter can be named whatever you like, but I highly recommend you name it response for your own sanity. To understand why this parameter is called response and what this function is, I am going to show you now what we would have in our background script. This will help to explain what is going on.

    /* background.js */
    
    chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {
        if (request.message === 'saveOptions') {
            // Save options here
            sendResponse({'message': 'Options were saved});
        }
    });

Alright, so lets take a look at what is going on here. We have a function from the Chrome API's and it is `chrome.runtime.onMessage.addListener()`. What this function does is it adds a listener so that when the `onMessage()` function is called, this script knows that it needs to do something with whatever message may have been sent. Now the `onMessage()` function takes one parameter, an anonymous function that takes three parameters. The three parameters that are passed to the anonymous function are the request that was sent (the message sent), the sender (what script sent the message), and sendResponse (an object that contains the message to be sent back as a response to the sender). This is where our `response` parameter comes into play! Before we dig into that though, lets take a look at the rest of the code in `background.js`.

Once we have gotten into the anonymous function we have placed an if statement to check what the message was. Remember, we choose to name or key-value pair `'message': 'saveOptions'` so when we do the check, we can use our key as a dot operator from the request object. So we check if the value of `message` is equal to `saveOptions`. Once we know that the message received was the one we sent, we save our options. After saving our options, we want to make sure that we send a response to the script that called the message. This is the only way the script will know if it succeeded or not!

Now if you look up at the `options.js` script you will see the console.log statement where we use the response we set to log out the message. There are other things that you can do, for instance you could print out the error if there was one by using `chrome.runtime.lastError`, and you will see I use that extensively throughout the code. One thing to note though is that you want to check if there was an error before printing the error. Use the below block of code:

    if (chrome.runtime.lastError) {
        console.log(chrome.runtime.lastError);
    }

The reason I say this is because if you fail to check if there is an error first, it will log whatever the last error was, even if you haven't caused any errors! (I know that sounds a little confusing, but trust me!).

Now you know how message passing works and hopefully this has given you some better insight into how the extension works! If you have questions please feel free to contact me or check out the Chrome Developer Documentation!