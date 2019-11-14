This is intended to be consumed from top to bottom, starting with JavaScript (often abbreviated to just 'JS') and followed up with ReactJS, React Native and architectural packages.

Assumed knowledge: That you have experience programming and have core principles fairly ingrained.

## JavaScript
[Codecademy Interactive JS Course](https://www.codecademy.com/learn/introduction-to-javascript). This course covers javascript a good bredth of core javascript features as well as the latest language features.

If you're just looking for a good review of new Javascript features, [this es6 ecmascript 2015 egghead video series](https://egghead.io/courses/learn-es6-ecmascript-2015) is good.

[Mozilla Developer Network (MDN) JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) is the ultimate source for JS language specifications. It should clear up any ambiguity. It also happens to be the first result for many JS related Google Searches.

## ReactJS
React Native utilises ReactJS for implementing UI, so shares a lot of resources and patterns such as JSX. Learning a bit of ReactJS is a good stepping stone into React Native, but you could skip this.

[The Official React Documention](https://reactjs.org/docs/getting-started.html#learn-react) is an excellent starting point that covers all the react principles, from installing react and starting a project, how react components work to how design react code structures.

[This Egghead course](https://egghead.io/lessons/react-hello-world-first-component) gives an excellent walkthrough that is concise and informative.

**Important:**
[The react Hooks API](https://reactjs.org/docs/hooks-intro.html) is the future of react, and the primary way we are implementing mobile. Do not use the class syntax whenever possible.

## React Native

React native is a cross platform app development framework. We don't really support iOS in this repository, but in theory we could!

The offical docs are a good source of truth:
- [Getting started](https://facebook.github.io/react-native/docs/getting-started) **Important: use React Native CLI Quickstart and target OS Android**, we do not use expo in this app and do not actively support iOS
- [API reference](https://facebook.github.io/react-native/docs/view)

[React Native Express](http://www.reactnativeexpress.com/modern_javascript) is a concise overview of the most commonly used RN features and packages. One gap is that we've migrated most of our repository to use the react hooks API.

## Android Emulation

[Android studio emulator](https://developer.android.com/studio/run/emulator) is a great choice, and should already be installed when following the React Native CLI [Quickstart](https://facebook.github.io/react-native/docs/getting-started) for Android.

## FlexBox
[Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) is a CSS tool for defining dynamic sizing and arrangement in interfaces that respond well to screen/window size changes.

[React Native flexbox](https://facebook.github.io/react-native/docs/flexbox) implementation is very similar but has some syntactic and API differences.

[flexboxin5](https://cvan.io/flexboxin5/) provides a nice interactive guide for figuring out the flexbox parameters that you may want.

## Redux

[Redux](https://redux.js.org/) is a state management tool which helps implement the [flux](http://facebook.github.io/flux/) architectural pattern. It was designed by facebook for react, but is not strictly a react only tool.

It is a more advanced topic that has a bit of a learning curve, but once understood it makes the state of an application and the manipulation of that state far simpler and consistent. The [redux docs](https://redux.js.org/introduction/getting-started) are a great place to start, once you are more familiar with JS, react & react-native.

## Finding Components and tools

[Node Package Manager (NPM)](https://www.npmjs.com/) is a great start and the main source of JS dependancies online. 
[JS.Coach](https://js.coach/react) is a good opinionated place to explore NPM packages, with better potential for finding powerful gems (that you may have missed directly in NPM or Google).

## Coding Style
We aim to use the latest Javascript language features in this repository. They are ever evolving, so keep learning and make the case to support new features if it makes our code easier.

This repository has [eslint](https://eslint.org/) rules configured that should help detect mistakes be it invalid code, or breaking style rules.

In terms of formatting, we use [prettier](https://prettier.io/) to automatically format code in a consistent way. Code how you want, then let prettier make it consistent with the codebase for you.
