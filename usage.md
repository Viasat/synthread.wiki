1. **Require SynThread with the alias `->` like this in Clojure:**
   ```clojure
   (ns your.ns.here
       (:require [lonocloud.synthread :as ->]))
   ```

   or like this if you use Clojurescript:

   ```clojure
   (ns your.ns.here
       (:require [lonocloud.synthread :as -> :include-macros true]))
   ```

2. **Always start a threaded block with Clojure's standard `->` macro or `->/do`**
   (see next point). This clearly identifies the topic to be threaded.

   ```clojure
   ;; good
   (-> {:first "John" :last "Smith"}
       (->/update :last first)) ;; replace last name with last initial

   ;; bad
   (->/update {:first "John" :last "Smith"}
               :last first) ;; replace last name with last initial
   ```

3. **Don't change the type (or shape) of the topic as it flows through.**
   In our experience, the threading macros are used to either dig into
   a deep data structure or are used to build a result by describing a
   pipeline of operations. The main difference between digging and
   building is that the type and shape of the threaded topic is
   changing or is constant respectively. We use synthread macros for
   building as a general rule.
   ```clojure
   ;; good
   (-> {:a 1 :b 2}
       (->/update :a inc)
       (->/in [:b]
         (->/for [n (range 3)]
           (+ n))))
   ;; returns {:a 2 :b 5}

   ;; bad
   (-> {:a 1 :b 2}
       (->/update :a inc)
       :b ;; type changed from map to number
       inc)
   ;; returns 3
   ```

4. **Use `->/as` to put the threaded value (or "topic") into a named local variable.**
   This is useful when you need to call a function or macro that needs
   access to the topic in some parameter slot other than the first:
   ```clojure
   (-> {:a 1 :b 2}
       (->/update :a inc)
       (->/as topic                             ;; label topic
       (->/when (> (:b topic) 10)
           (assoc :large-b true))))
   ```
   Standard destructuring is supported by `->/as`:
   ```clojure
   (-> {:a 1 :b 2}
       (->/update :a inc)
       (->/as {:keys [b]}                       ;; destructure topic
       (->/when (> b 10)
           (assoc :large-b true))))
   ```
   Additionally, a special destructuring form is supported allowing the
   use of functions. Passing a threaded form will implicity insert the
   topic at the front and use the last argument as the binding label. For
   example:
   ```clojure
   (-> {:a 1 :b 2}
       (->/as (-> vals (->/apply max) max-val)  ;; use functions on topic
       (->/when (> max-val 10)
           (assoc :large-val true))))
   ```

5. **Clojure's `do` and `doto` macros are useful in these threading
   contexts, so don't be afraid to use them.** `do` lets you stop
   threading, and yet pass a result to the next threaded step:
   ```clojure
   (-> {:a 1 :b 2}
       (->/update :a inc)
       (->/when we-should-reset?
       (do {:a 0 :b 0}))  ;; see also ->/reset function
       (->/update :b inc))
   ```
   This can be particularly useful in conjunction with `->/as`:
   ```clojure
   (-> {10 :orig, 20 :orig}
       (->/as topic
       (do
           (reduce #(assoc %1 %2 :default) topic (range 5)))))
   ```
   On the other hand, `doto` is nice when you do *not* want to pass a
   result to the next step:
   ```clojure
   (-> {:a 1 :b 2}
       (doto prn)
       (->/update :a inc))
   ```
   The debugging `prn` above works, but the patten rapidly becomes
   awkward if you want to provide a label to the prn. That would actually
   require a combination of `->/as` to label it and `do` to prevent the
   topic from being printed before the label because of threading. This
   is exactly the purpose of `->/aside`:
   ```clojure
   (-> {:a 1 :b 2}
       (->/aside topic        ;; note the body is entirely unthreaded
       (prn :topic topic)
       (println "Note: b is currently" (:b topic))) ;; return value is ignored
       (->/update :a inc))
   ```

6. **In addition to the threading macros, two helper functions are also
   available: `->/reset` and `->/apply`.** Use `->/reset` to set the value
   of the threaded topic (similar to Clojure's `reset!`) and use
   `->/apply` to call a function with the threaded topic as its first
   argument (similar to Clojure's `apply`).
   ```clojure
   ;; example of ->/reset
   (-> false
       (->/reset true))
   ;; returns true

   ;; example of ->/apply
   (-> [0]
       (->/apply conj [1 2 3])  ;; => (conj [0] 1 2 3)
       (->/apply [conj 4 5 6])) ;; also works!
   ;; returns [0 1 2 3 4 5 6]
   ```

## Quick Reference
### Control Flow Macros
These macros aid in control flow in some way and do not change change
the threaded topic.
```clojure
   (->/do t form*)
   (->/let t [] form*)
   (->/when t expr form*)
   (->/when-not t expr form*)
   (->/for t [] form*)
```

## Updater Macros
These macros make it convenient to update just a part of the overall
topic by threading just that part through their body.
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
These macros and functions are to it convenient to define and debug
threaded forms.
```clojure
   (->/reset t value)
   (->/apply t f arg*)
   (->/aside t form*)
   (->/fn [] form*)
```

## Accessing the current topic with `<>`
It is possible to refer to the current value of the threaded topic by
any form in the above macros by using the variable: `<>`. In addition,
two special binding macros are available inside any synthread macros
with a binding area. These are useful for doing two things with the
current topic: updating it and binding value of the topic either after
the update or before it.
```clojure
   (->/upget key updating-form getting-form)
   (->/getup key getting-form updating-form)
```
