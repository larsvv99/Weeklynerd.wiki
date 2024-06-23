# Declarative design vs imperative design

## Music

### Different approaches
* Mozart - Classical - written notes
* Miles David - Jazz - improvise 

## Programming 

### Imperative programming 
Write the code what to do.

### Declarative programming
Not step by step instructions, but specify the output.

### How does this work for the world wide web
* HTML is a declarative language (structuring documents)
* CSS is a declarative language (Giving suggestions for the web browser)
* JS is Imperative language (Lots of things to do with but it comes with a cost)

HTML and CSS continue working when something is wrong and so they are very forgiving. Javascript is less forgiving because when there is a error the whole code will not work.

## Mindset declarative/ imperative 

You can make a div as a button but their is a lot of Javascript code needed, while when you use a button element in html you get all the rules and interactions with it.

Use only Javascript if you can only do it with Javascript.

"Javascript should only do what only Javascript can do" [Client side javascript in the web browser] ~ Jeremy Keith

You can give suggestion to the browser
So instead of dictating what the size is and which place will have a padding you can give suggestion to the browser.

`font-size: 16px;
padding-inline-start: 16px;`

`font-size: 1rem;
padding-inline-start: 1rem;`

But you can also give to much control to the user so you can set borders like this:
`font-size: clamp(1rem, 0,5rem + 0.666vw, 1.5rem);
padding-inline-start: 1rem;`

Site: utopia.fyi

With these you can take a bit of control back by setting boundaries:
* calc()
* clamp()
* min() and max()
* fit-content
* min-content and maxcontent()
* repeat()
* minmax()

Site: buildexcellentwebsite.es

## Is declarative design > imperative?
It depends, on what:
* culture 
* design systems
* The medium

Thinking
* analytical thinking (zooming in)
* systems thinking (zooming out)

Articles: a dao of web design and responsive web design [Ethan marcotte]






