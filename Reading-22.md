# Read
## hooks api
[Link](https://reactjs.org/docs/hooks-overview.html)
Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes. (We don’t recommend rewriting your existing components overnight but you can start using Hooks in the new ones if you’d like.)
## effects hook
[Link](https://reactjs.org/docs/hooks-effect.html)
What does useEffect do? By using this Hook, you tell React that your component needs to do something after render. React will remember the function you passed (we’ll refer to it as our “effect”), and call it later after performing the DOM updates. In this effect, we set the document title, but we could also perform data fetching or call some other imperative API.

Why is useEffect called inside a component? Placing useEffect inside the component lets us access the count state variable (or any props) right from the effect. We don’t need a special API to read it — it’s already in the function scope. Hooks embrace JavaScript closures and avoid introducing React-specific APIs where JavaScript already provides a solution.

# Skim
## global state management with hooks
[Link](https://blog.usejournal.com/global-state-management-with-react-hooks-5e453468c5bf)
# Watch
## making sense of hooks [Link](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)
# Bookmark
## use hooks
## hooks list
## hooks api reference