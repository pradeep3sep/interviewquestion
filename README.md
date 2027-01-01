working on a **market research platform** that helps companies understand customer opinions and experiences before launching or improving their products or services.

working on a project for Jasper Colin,has around eight internal products. opportunity to work on two of these products: One-on-One Interviews and Diary Studies

The platform has two main panels:

**1. Client Panel**

The client panel is used by companies that want to conduct market research. They can create a study and provide all the necessary details, such as:

- Study details – information about the product or service they are planning to launch.
- Interview slots – available dates and time slots for conducting interviews.
- Screener questions – questions used to filter and identify suitable participants for the study.
- Recruitment details – requirements for participants, including demographics, eligibility criteria, and incentive or payment details.
- Reports – insights and findings collected during the research process.

**2. Expert/Participant Panel**

The second panel is designed for research participants or experts. They can log in, view the available studies, and participate in the studies they are eligible for.

Depending on the type of study, they can share their feedback through text, video recordings, or one-on-one interviews.

The collected feedback and research insights are then shared with the client company. Based on these insights, the company can make informed decisions and improve its products or services before launching them in the market."

## **2. Understanding the two technical terms**

It's important to understand these two concepts because interviewers might ask you about them.

**One-on-One Interview**

<details>

It is a qualitative research method in which a researcher conducts an individual interview with a participant to understand their opinions, experiences, expectations, and feedback about a particular product or service.

**Example:** A company wants to launch a new mobile application and interviews 10 users individually to understand their expectations.

</details>

<br>

**Diary Study**

<details>

It is a qualitative research method in which participants record their experiences, activities, thoughts, and feedback over a specific period of time.

Participants can submit their feedback through text, photos, or videos.

**Example:** A company wants to understand how people use a fitness application. Participants use the application for seven days and record their daily experiences and feedback.

**Interviewer:** What is the difference between One-on-One Interviews and Diary Studies?

"One-on-One Interviews are conducted individually between a researcher and a participant, where feedback is collected through direct interaction.

On the other hand, Diary Studies are conducted over a specific period of time, where participants regularly record their experiences and feedback.

The main difference is that One-on-One Interviews provide direct feedback at a particular point in time, whereas Diary Studies help us understand user behaviour and experiences over time."

</details>

<br>

> ### Project architecture

#### *1. High-level architecture*

Your project follows a *modular, component-based frontend architecture with centralized state management and service-based backend integration.*

#### *2. Technology stack*

Based on the technologies we've discussed and the code you've shared:

| Layer                    | Technology             |
| ------------------------ | ---------------------- |
| Frontend framework       | Next.js 14             |
| UI library               | React 18               |
| Language                 | TypeScript             |
| Styling                  | Tailwind CSS           |
| UI components            | Shadcn UI, Radix UI    |
| Icons                    | Lucide                 |
| Global state             | Redux Toolkit          |
| API management           | RTK Query              |
| Server state             | TanStack Query v5      |
| Form management          | React Hook Form        |
| Validation               | Zod                    |
| Rich text editor         | TipTap                 |
| Notifications            | React Hot Toast        |

<br>
<br>

- Guess output - Star
- JS
- TS
- System design
- Polyfill - pratice map,filter,reduce, flat

<br>

- Html, css
- React 
- Next

<br>

- Node js
- SQL
- mongodb
- Redis

<br>

- System Design BE
- Docker

<br>

- Vue 
- Nuxt

<br>

- Testing
- write based

<br>

--------------Pratice based------------
- JS code of debounce
- Polyfill of map,filter,reduce,flat
- 10 SQL pratice
- api call with input html table, data filtering, customDebounce,custom fetch
- Class with static, extends, get, set
- Select and checkbox

<br>

--------------Node js------------
- Version initially and now
    - express - 4 to 5
    - node - 14 to 26
- How you gonna upgrade the node version in project
- Difference Between SQL & NoSQL - 6
- When will you choose SQL - 3 + 1
- When will you choose NoSQL - 2 + 1
- ACID principle
- SOLID Principle
- Case of next() middleware in express - empty,randomstring,route
- how you gonna design the logout from a device and logout from all device functionality.
- Starting server
- Node js architecure diagram
- Main Features of Node.js- 5
- Core Modules - 7 and its few function
- Event driven archicture of node js, real example not the event emitter
- Event emitter in node js, 4 methods of it.
- Node.js Cluster or Worker Processes
- CommonJS Modules (CJS) vs ES Modules (ESM) - 1
- Event loop, its diagram
    - Timer - Callback of setTimeout, setInterval added to callback queue
    - Poll - I/O callbacks
    - Check - callbacks scheduled by the setImmediate
    - Close - callbacks associated with closing operations, such as socket closures

    each process.nextTick() and Promises
- Thread pool working
- Is node js single thread or multi thread
- Payment gateway intergration
- How you gonna upgrade the node version in project
- How to handle CPU-intensive tasks
- what is Worker Thread or child thread
- How can you monitor the performance of a Node.js app
- Prevent memory leaks in node - 5
- security best practices for Node.js - OWSAP - basically FE + authenticate,autho + db hash + rate limiting
- what is node js streams, and backpressure
- handle errors in Node.js - 4
- How do you optimize Node.js performance
    - Cluster
    - Caching
    - Compression
    - Database query - (n+1)
    - Streams
    - Connection pooling
    - promise.all
    - modify the regex
    - worker thread
    - rate limiting
- Api versioning
- what is API Backward Compatibility
- use of app.use(), app.get(), router.get()
- Error-Handling Middleware structure
- Top 5 REST Guideline
- Concept of Idempotence in RESTful APIs
- Folder Structure of a REST API Project in Node.js
- Code wise How you authenticate the request
- bcrypt salt round, internal also
- Mongoose -ODM
- Database Sharding
- CAP theorem
- Lambda functions

<br>

--------------SQL------------

- How will you check and optimize the SQL Query - 1 and 2 respectively
- difference between RANK(), DENSE_RANK(), and ROW_NUMBER() and its query
- Filtering data (WHERE) - =><=, !=, AND, OR, IN
- Sorting
- Diff UNIQUE & DISTINCT 
- Select me jab DISTINCT use karte h to next to distinct hum jise unique chahte h wo likhna hoga
- while updating what to keep in mind
- for adding string
- INT, VARCHAR(), PRIMARY KEY, AUTO_INCREMENT
- function - COUNT, SUM, AVG, MIN(), MAX() - Remeber GROUP BY use kra ya nhi ishme to
- Jab group by kare to same cheez select me bhi chaiye, also select me window function aur jisse group kia h wahi hi rahega, extra like name etc nhi work karega
- WHERE and HAVING in GROUP BY 
- Partition By - defination
- Transactions and AutoCommit
- Foreign Keys
    - in which table we add the it
    - syntex (2 thing)
- JOIN - Diff btw INNER JOIN, LEFT JOIN, RIGHT JOIN, Self Join and syntex
```sql
SELECT users.name, addresses.city
FROM users
INNER JOIN addresses
ON users.id = addresses.user_id;
```
- Over clause
- create table and add data in it
- Top 10 MySQL query interview questions
- MySQL Indexes
    - key whose index is created automaically - 3
    - cost of indexing - 2
    - concept of single and multi column index, tricky working in multi column index
- Subqueries in MySQL
    - can be used  - 3 places
    ```sql
    SELECT id, name, salary
    FROM users
    WHERE salary > (
        SELECT AVG(salary) FROM users
    );
    ```
- PostgreSQL k changes vs mySQL
- When will you choose MySQL vs PostgreSQL

<br>

--------------MOngoDB------------
-  insertOne, insertMany (data,options) along with ordered: false 
- updateMany, updateOne(filter, data, options) - set , unset functionality, upsert
- deleteOne, deleteMany(filter)
- find, projection

<br>

--------------Redis------------

- what is Redis, its expiration time EX PX
- Data Persistence in Redis
    - Redis Database Backup
    - Append Only File
- How you store nested object
- What happens if two requests simultaneously encounter a cache miss


<br>

--------------System Design BE------------
- S3 upload - from node, pre-signed url with key, also multipart upload from S3
- EC2 Auto Scaling Group (ASG)
- configure auto scaling
    - Launch Template
    - Auto Scaling Group
    - Scaling Policy
- Difference between Target Tracking and Step Scaling
- Application Load Balancer (ALB)
    - Target Group
    - Health Checks api call
- Real-world architecture of ASG and ALB
- Load balancing algorithms
    - Round robin
    - Least connection
- Public subnet and private subnet
- SQS, before and after SQS, diagram part name, visibility, DLQ, polling
- SNS, pub-sub, diagram of SNS
- Combined diagram using the SNS, SQS
- 10,000 request - 6 + 5 in DB
    - Load Balancer
    - Horizontal scaling
    - Redis caching
    - Database optimization (indexing, pooling, pagination, Fetch only the required columns, Avoid N+1 queries.)
    - Rate limiting
    - SNS, SQS
-Strucure of JWT and inside each
- Various http response code
- api is start giving the timeout - 5
- 20 lakh (2 million) records in your database 
    - Pagination - 2 type
    - indexing, avoid select *
    - Optimize join
    - HTTP Streaming
- Stages of CI/CD pipeline
- How would you handle 10,000 concurrent database connections - 5
- Why you have considered the microservice instead of monolithic - 3
- Suppose only 1 ticket left and it is visible to 100 person and 100 person request it at same time - 2

<br>

--------------Next js------------

- SSR issue
- when api fails on server side how you manage it - 2 ways (hint- its not redirect)
- Rendering strategies: 5 types
    - Kaise every one is different from other
- SSR vs CSR (5 points)
- How Hydration happens in terms of DOM and virtual dom, How hydration fails
- importing the server compoent in client
- App router vs Page router (loading, route level error, default rendering, api call,route grouping, parallel route, intercepting route)
- App Router vs Pages Router Folder structure
- Side by side function compare of page and app router
- Folder Structure of all files in next js(Search Keyword)
- Static route
- Dynamic route
    - static build
    - dynamic build
- generateStaticParams
    - dynamicParams
    - multiple handling
    - ISR case - revalidate export
- Catch-All Route Segment & optional Catch-All Route Segment
- middleware.js (matcher)
- Route Groups & Private Folders
- parallal route, default and its sign also the URL behaviour in notes
- Intercepted Routes and its sign
- Meta data updation - 2 ways and which file we can add
- fetch(`https://...`, { cache: 'force-cache' | 'no-store' })
    - when fetch is not cached- ie except get method
    - revalidate, 2 ways of using
    - revalidateTag('posts') (It is ondemand revalidation tags)
    - RevalidatePath (It is ondemand revalidation tags)
- use client, use server(server action ie form submissions on server side is called the server actions and also implementaion)
- diff b/w template and layout
- How you manage the forms in react

- useFormStatus - 1 thing we get
- useActionState earlier useFormState - 3
- usePathname
- useSearchParams
- useOptimistic
- useParams
- useRouter
- rewrites
- useSelectedLayoutSegments

- How dyncmic params behave in static and ISR website

Nuxt vs Next
- dynamic route is [slug]/page.jsx in app type in next but slug/_id.vue for file _slug/index.vue for folder
———
- shop/[…slug].jsx use hota h yha aur app me shop/[…slug]/page.js use hota h
- Shallow Routing
- _app.js - its use case 3
- getStaticProps - its return(more than 3) and context
- Incremental Static Regeneration (ISR) - revalidate
- getServerSideProps(context)
- getStaticPaths - return & fallback(true|false|blocking)

- metadata
- _document.js
- `<Script>`

<br>

——-----------ts-------------—-
* Union Types
* Literal Types
* Unknown vs Any 
* Difference Between Type Aliases and Interfaces - 4 points
* Constraints
* Call Signatures
* Index Signatures
* Readonly takes generic
* Pick, Omit - ye object k h
* Extract, Exclude - ye union k h
* Partial, Required, NonNullable
* `Record<Keys, Type>`
* exception of tuple - how you manage
* keyof type operator - yha type k against keyof use hoga, na ki object - real object pe typeof then key of use karo
* ReturnType<> - here also type function, if using normal fn then with typeof fn()
* Indexed Access Types
* Mapped Types
* Utility types
* Typecasting
* Children - RectNode
Event	Type Annotation
onClick	MouseEvent
onChange	ChangeEvent
onSubmit	FormEvent
onKeyDown	KeyboardEvent
`ChangeEvent<HTMLInputElement>`

<br>

———-----------react—----------------——

- Render phase vs commit phase - 4
- React phase of 1st load and state update
- Types of component in react - 3
- Types of errors in react - 4
- How using useref makes it to call the uncontrolled component
- Second argument of react memo
- functional vs class component - 5
- flux
- forward refs
- redux persist, localstorage and external package
- limitations of useRef - (4)
- Other than useeffect, is there any other lifecycle method (details of 3rd hook, use & code & occur in which sequence)
- error boundaries me 2 thing code me, what type of error it catches
- error not caught by error boundaries, how we handle
- 2 example of lazy load (1 in router and 1 in component)
- Code spliting without lazy load
- React patterns - 6 please write code
- limitation of contextapi - (4)
- when we needed the needed the redux, - above 4 + 1
- features of react 18 - 4
- Different ways to manage state - 5
- How to pass a component from parent to child - 3. write code
- React.memo and useMemo, usecallback syntax code
- JSX and react.createElement, babel
- what is custom hook, and its conditions(4) and example
- why not to use setCount(count++) instead use setCount(prev => prev + 1);
- useRef vs useState
- Try to use less ref hook, it directly update the DOM without comparing the virtual DOM
- default props - before 17 it is used, now using directly default
- batching, diffing, reconciliation,React Fiber
- portals in React
- useEffect and useLayoutEffect (3 point + 1 point)
- useDeferredValue, useTransition Hook
- useImperativeHandle
- When we will use the local state, usecontext, redux toolkit, and localstorage
- What will happen if you use props in initial state?
- React lifecycle with 3 phase
- React unidirectional flow
- Defination of Concurrent Rendering, also method (4)
- Rule of Thumb in memo (4 point)
- createSelector - helper that calculates derived data from Redux state and remembers the result
- Hooks which can be used in performance optimization - 5 
- React Fiber and how does it differ from the old reconciliation algorithm
- Suspense beyond lazy loading - 1
- Optimze react app - 9 (answer is in system design)

<br>

———Vue———

- what is Lifecycle hooks defination, various Lifecycle hooks defination(when it runs)
- plugins - 4
- vue reactivity
- v-bind, v-model, difference between them
- code splitting in vue
- supported modifiers on model - 3
- slots and its type - 4
- props validation -  (1 generic+3specific) possible prop ye search karo 
- Nested routes
- route guard - 2 ways
- filters
- merging strategies in mixins - 2
- dynamic components
- async components
- `<keep-alive>`, v-once not `<v-onec>`
- force update
- deep selectors
- two way computed property
- Is recommended to use async for computed properties. then how we handle it, watch
- Why the component data must be a function
- Fallthrough Attributes - 4
- provide/inject used in parent/child respectively
- Namespacing, Binding Helpers in modules

- Keep in mind below ones are used in computed
    - mapState
    - mapGetters

- Iska usage dekh lo methods me use hota h and direct bn jata h
    - mapMutations
    - mapActions
- action ko dispatch karte h mutation ko commit karte h
- How can you write duplicate virtual nodes in a component
- How to make router param changes as reactive
- Event Bus and its 3 points
- fallthrough attribute
- VueX store structure
    - state
    - mutations
    - actions
    - getters
    - Nested modules


-----vue3----

- What are new features introduced in vue 3 - 6
- What is the difference between the Options API and Composition API - 4
- What is reactivity in vue 3
    - Defination
    - main thing
    - Internally
- Lifecycle in vue 3 - how we adjust one missing from vue 2
- Can we use Options API and Composition API together?
- What is the difference between app.use(), app.component(), and app.directive()
- Can we access `this` keyword inside the setup function?
- ref() - 1 way to consume and 2 way to update
- Difference between the ref and reactive - 2
- Proxy of reactive - 4
- Destructurig of reactive - problem and solution
- When the reactivity gets lost of reactive data - 2 ways
- Keep in mind, destructing toRefs we have to update through .value
- Additional case of ref passed in reactive
- Computed syntex
- What is the use of toRefs
- Difference between toRef() and toRefs(), coding synex because return value is differenr for each - 2
- Router in vue 2 vs vue 3
- Props and emit in vue 3 ie defineprops and defineemits
- What is a Composable and main one thing
- Ek debounce, fetch composable and api called table
- Keep in mind we can use the compose as state sharing by keep it outside

- Watch
    - normal watch
    - watching on two
    - watch on object
    - watch on some key of object
    - stop watching
    - immediate and deep
    - flush timings
- Difference between watch() and watchEffect() - 3
- We can stop the watch and watcheffect in same way
- readonly
- shallowRef, how to trigger manually
- ref vs shallowred - 1
- shallowReactive
- Difference between shallowRef() and shallowReactive()
- Keep in mind in both of the above we assign new object in it
- markRaw() and toRaw()
- Suspense, v-memo

- Pinia 
- folder structure of store, store file code - state,getters,
- How to consume it, if we destructing it.
- How to access one store in other store
- Async operations in store

<br>

————— Nuxt —————

watchQuery
`_` prefix for dynamic pages

<br>

———-----------—JS--------------———
- How .then vs await gets executed
- Async defination (JS md file top)
- LET VAR CONST - 4
- What is the purpose of template tag in html
- Promise.race, Promise.any
- defination of iife, and purpose
- splice vs slice
- prototype and prototype inheritance
- What is the difference between classical inheritance and prototypal inheritance
- scope and type and scope chain
- Object.entries(newObj), Object.keys(newObj), Object.values(newObj)
- Web Worker
- web components, shadow dom
- What are the differences between cookie, local storage and session storage - 3
- protoype createion - 3 ways
- ES 6
- normal function vs arrow function - 4
- When we talk about the variable like let or var, then it is based on position where the function is written, while for the "this", it refers to where is called.
- Infinite Currying
- also get the solution for the sum(1)(2)
- Var and function declaration are hoisted while let, const and classes in TDZ
- Debounce code and throttle code
- different error names - 4
- Call, Apply, and Bind
- This in various condition
    - Arrow Function IIFE
    - nested normal function in object
- Object.keys() ishme na hi prototype aata h na hi defineProperty aata h
- for loop me prototype aata h
- static in classes outsider constructor in classes
- get and set in the class
- How you make deep copy with existing functions
- Obj vs map - 4
- Higher order function
- reduce function 2 cases
- What is the difference between null and undefined - 2

------------- HTML & CSS-------------
- use a srcset
- box model or box sizing in css
- adjacent and general sibling in css sign and work
- What is the difference between the flexbox and grid,when we will choose grid and flex box. How you gonna define its usablity
- difference between inline, inline-block, and block
- Ways can we add CSS to our HTML file.
    - style tag

———Misc———
- Can you give an example of an @media property other than screen
- When should you use translate () instead of absolute positioning
- Advantage of preprocessor - 4
- How would you approach fixing browser-specific styling issues - autoprefixer

———S.Design——
- Defer means end
- Suppose there is scenario where user is using it, as the time passes it is getting slower, what could be the reason and how you will resolve it - 3
- When will you choose the SSR over the CSR - 6 - not the common answer
- When you will choose the csr over ssr - 4
- CSR vs SSR - 7
- Design of light/dark mode and theme
- Handle token refresh and concurrent api request when got the 401 error
- microfrontend and package (Module federation)
- Module federation configuration, shell and remote
    - remote - 3
    - shell - 2
- shared UI kaise manage krte h, communicate, routing and nested routing, exposed the state to remote
- How do microfrontend communicate - 1
- Scalable code in react - 10
- Optimze react app - 9
- Access and refresh toke, flow when using the one jwt, flow when using the both. Token rotation also
- Accessibility in React - 5
- Core web vital manage
- 3 -ve & +ve of vue and react
- When you will chosse react and vue - 4
- FE optimization in tagic project - 3 point
- SEO Points
    - Meta Tags like title, description
    - OG Tags
    - JSON LD
    - url
    - Canonical Tags

Security
1. XSS - 3 points in all
2. CSP headers
3. Iframe protection
4. Security Headers
5. Client storage security
6. Dependency Security
7. Permissions Policy
8. CSRF
9. CORS
10. SRI

Critical resource rendering
- Dom,cssom, render tree, layout calc, paint 
- what are the points you will keep in mind while creating a project from scratch - 10
- Lets say your build time gets increased by 8 min, how you will resolve this issue - 5
- Order in which component files are parsed
- Memory leaks - 4 point and how you will check it and prevent it
- 8 Popular Network Protocols
    - HTTP
    - HTTP 3
    - HTTPS
    - Websocket
    - TCP
    - UDP
    - SMTP
    - FTP
- Communication Technique - 5
- What is webhook and what is the difference between the webhook and api
- Normalization of data
- How would you keep cache and database in sync

<br>

————--------------Testing--------------————————
- Code coverage can be check by npm test -- --coverage, exact figure is not in my mind but mostly part is covered.
```
----------------|---------|----------|---------|---------|-------------------
File            | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
----------------|---------|----------|---------|---------|-------------------
All files       |     100 |    82.35 |     100 |     100 |                   
 src            |     100 |    81.81 |     100 |     100 |                   
  App.jsx       |     100 |    81.81 |     100 |     100 | 23-25             
 src/components |     100 |    83.33 |     100 |     100 |                   
  UserTable.jsx |     100 |    83.33 |     100 |     100 | 53                
----------------|---------|----------|---------|---------|-------------------
Test Suites: 1 passed, 1 total
Tests:       5 passed, 5 total
Snapshots:   0 total
```
- Branch here means case of if and else, if is covered then 50% covered
- Stmts and lines 


- Lifecycle methods of jest, stage of execution
- Matchers, type of matcher - 8
    - Equality 
    - Truthiness 
    - comparison
    - Regex
    - Array and object
- Testing async code - 4
- What is Mocking. We moke the external function, package or module
- mocking directly axios
    ```js
    jest.mock("axios");
    axios.get.mockResolvedValue({ data: { name: "John" } });
    ```
- We only do the Unit testing and component testing
- Defination of above both, why we use the Jest + RTL
- Render, screen, userEvent of RTL
- What to pass in expect when rendering
- function in screen
    - getByText
    - getByRole
    - queryByText - for not in dom
    - findByText - use await before it
    - findByRole - use await
- various userEvent and its code
    - click
        ```js
        await userEvent.click(screen.getByRole("button", { name: increment }););
        ```
    - input
        ```js
        await userEvent.type(screen.getByPlaceholderText("Email"), "john@gmail.com");
        ```
- check condition - toBeInTheDocument() or not.toBeInTheDocument()
- Check 4 phase of last testing code added

————————————

- code - 21, 88,93,103
- BFS DFS - pre,post-in
- valueOf, toString
- str[i].charCodeAt()
- String.fromCharCode();

9 Algorithm 
1. Hash Map alogo
2. Prefix sum algorithm
3. Two pointer algorithm
4. Two Sum Algorithm
5. Sliding window algorithm
6. fast and slow pointer algorithm
7. Monotonic stack algorithm
8. BFS and DFS algorithm
9. Backtracking algorithm

<br>

```
https://github.com/typescript-cheatsheets/react
https://github.com/PaulLeCam/react-leaflet
```

<br>

### make notes of below
```
https://github.com/pradeep3sep/Awesome-JavaScript-Interviews/blob/master/Javascript/arrow-function/when-not-to-use-arrow-function.md  // iska event wala
https://github.com/pradeep3sep/Awesome-JavaScript-Interviews/blob/master/Git-and-Github/git-rebase/git-rebase.md
https://github.com/pradeep3sep/Awesome-JavaScript-Interviews/blob/master/Git-and-Github/IMPORANT-Gitignore-a-file-thats-ALREADY-PUSHED-to-Git%20.md
https://github.com/pradeep3sep/Awesome-JavaScript-Interviews/blob/master/Collection-of-Popular-Problems-with-Solutions/careercup/google-biz-trip-boardingPass.js
https://www.atlassian.com/git/tutorials/merging-vs-rebasing
what is the difference between cache-control:no-cache and cache-control:no-store?
```

<br>



### Good website, must see
```
https://jser.dev/series/react-source-code-walkthrough
```

```
https://www.patterns.dev/
```

```
https://www.greatfrontend.com/prepare/coding
```

```
https://www.youtube.com/watch?v=3PHXvlpOkf4&ab_channel=freeCodeCamp.org
```

```
https://www.youtube.com/watch?v=v_fwMoTVmqw&list=PLe3J6mZBq1xUs529Z-IHiCix4KBm0uLp1&ab_channel=JsCafe
```

```
https://www.youtube.com/watch?v=ZrMO0bCGwFg&list=PLKhlp2qtUcSYQojD5G-ElgHezoCyq2Hgo&ab_channel=RoadsideCoder
```

<br>

### Repo for the various react package
```
https://github.com/pradeep3sep/All-react-details-AtoZ

https://demos.gsap.com/explore/
```

If you want to understand any JS concept with help of multiple refrence website and video, refer below repo
```
https://github.com/leonardomso/33-js-concepts
```

<br>


### Pending Repo

```
https://github.com/pradeep3sep/frontend-interview-preparation-kit
```

<br>


### must see repo - Done
```
https://github.com/jayesh2906/JavaScript-with-JC/tree/master
https://github.com/pradeep3sep/Awesome-JavaScript-Interviews
https://github.com/sadanandpai/frontend-mini-challenges
https://bigfrontend.dev/react
https://github.com/ryanmcdermott/clean-code-javascript
```


<br>


### Done Repo
```
https://github.com/pradeep3sep/javascript-questions-machine-code
```
```
https://github.com/pradeep3sep/bulletproof-react
```
```
https://github.com/pradeep3sep/reactjs-interview-questions
```

```
https://github.com/pradeep3sep/javascript-interview-questions
```
