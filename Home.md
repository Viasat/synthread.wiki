# Synthread Docs
## Conventions and Suggestions
TODO: copy suggestions from README

## Quick Reference:
### Control Flow Macros
These macros aid in control flow in some way and do not change change the threaded topic. 
```clojure
   (->/do t form*)
   (->/let t [] form*)
   (->/when t expr form*)
   (->/when-not t expr form*)
   (->/for t [] form*)
```

## Updater Macros
These macros make it convenient to update just a part of the overall topic by threading just that part through their body.
```clojure
   (->/update t key1 form1, key2 form2, ...)
   (->/first t form*)
   (->/second t form*)
   (->/last t form*)
   (->/each t form*)
   (->/rest t form*)
   (->/drop t n form*)
```

## Supporting Macros and Functions
These macros and functions are to it convenient to define and debug threaded forms.
```clojure
   (->/reset t value)
   (->/apply t f arg*)
   (->/aside t form*)
   (->/fn [] form*)
```

## Accessing the current topic with `<>`
It is possible to refer to the current value of the threaded topic by any form in the above macros by using the variable: `<>`. In addition, two special binding macros are available inside any synthread macros with a binding area. These are useful for doing two things with the current topic: updating it and binding value of the topic either after the update or before it. 
```clojure
   (->/upget key updating-form getting-form)
   (->/getup key getting-form updating-form)
```