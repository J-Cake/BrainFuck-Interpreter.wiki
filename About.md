# What is BrainFuck

BrainFuck is a Turing-complete programming language developed in 1993 by Urban Müller. Turing completeness refers to the ability to perform calculations at the same level a general purpose language such as Python, JavaScript or Lua - given enough time and experience, however. What sets BrainFuck apart from these however is its purpose. As you might be able to work out from its name, it's designed to, well, fuck with your brain. It is not designed to be a usable, friendly, powerful language. No, quite the opposite. It's designed to be a challenge. A fun and tricky puzzle for the those willing to have their brains fucked with. 

# Why is it different

In a traditional language such as the ones mentioned above, the programmer issues commands through a syntactical pattern similar to spoken language. This makes the usage of these languages as simple as possible as they are grammatically familiar. BrainFuck on the other hand creates its challenge by restricting the programmer to seemingly nothing. The challenge is to be able to make use of just 8 commands (Excluding I/O commands, just 6) to achieve what programmers of other languages would with entire dictionaries of functions. As a demonstration, below is a list of BrainFuck's vocabulary.

```
> < + - [ ] . ,
```

The commands are: Increment Pointer, Decrement Pointer, Increment value, Decrement Value, Begin Loop, End Loop, Print and Prompt

The loop functionality repeats the code between the parentheses until the value at the current pointer is 0. Applying this functionality with the remaining functionality allows the programmer to construct arithmetic and logical functions.

# How would I use it

BrainFuck is not something that can be learned overnight. It needs to become familiar until it can be made efficient use of. So if you do find yourself taking an interest in my project, below are a few things to note.

* Unlike traditional programming languages, BrainFuck doesn't need to worry about hardware interactivity, error handling or memory. Instead anything you can type into a BrainFuck file will be interpretable. Though only the above 8 commands will do actual work. As a result, BrainFuck files often present themselves in minified form, where no whitespace, notation or general idea of tidiness exists. 

* BrainFuck can come with many alternative syntaxes. The one I chose to use was just one I was familiar with. Especially in older documentation or resources, does this become apparent. If you do come across this, just make a note of the syntax style of the dialect.

* BrainFuck should be fun. If you enjoy tinkering with highly incapable machines and trying to make them do cool things, let BrainFuck be your playground. But if you find it getting frustrating, maybe try doing something more productive 😁.

# More notes

If you've read this Repo's README, you may note that I mentioned building a computer capable of running BrainFuck code. I wasn't joking. I've wanted to do that for a long time. If you know a thing or two about electronics and would like to help me out with this project, please contact me, I'd love some help.

