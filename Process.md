## Process and Meta-Documentation

## Design and Iteration

Much of our initial design work and research was done on a Miro board, which can be found 
[here](https://miro.com/app/board/uXjVKQvp0qs=/?share_link_id=851022569853). 
In it, we have our 
### Initial Research and Ideas, Brainstorming
which consisted of finding various images, ideas, drawing, and just a general view for what we do and don't like from certain variations of a sentiment tracker. From there, we picked out what we felt were the elements that attracted us to each design to form our

### Idea Basis
where we had an overview of how to structure the general idea of the widget styling and such. This also included the general functionality, which we used user stories to help us influence our decisions. This let us to the creation of our

### Issues
for each of the roughly designated tasks that we broke down into their own issues. These included things like the basic functionality, graphics, documenation. As more things were required / bugs found / new ideas, they were added to the github issues. 


## Issue Tracking

In this, we also created our own milestone to group all of our issues together for this widget, given that it's all kind of "scoped" together.

In addendum, we created our own status tags:
- `[STATUS] NEW`
- `[STATUS] IN-PROGESS`
- `[STATUS] OPEN`
- `[STATUS] READY FOR TEST`
- `[STATUS] DONE`

These tags follow pretty trivially in their use, but the main distinction is that when someone is ready to PR into our `dev` branch, the ticket would be in `READY FOR TEST`, and once it has been merged it would be in the `DONE` state.
Then, since GitHub can automatically close issues if there is an associated pull request, once our "sprint" is concluded, we make 1 big PR from `dev` to `main`, including all of the tickets that are in the `DONE` state in the body.

This is thusly our workflow, and we found it to be fairly effective, giving us a good way of seeing what needs to be done at a quick glance.
