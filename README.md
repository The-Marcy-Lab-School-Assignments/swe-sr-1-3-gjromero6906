# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

According to MDN," the `findIndex()`method of array instances returns the index of the first element in an array that satisfies the provided testing function. If no elements satisfy the testing function, -1 is returned". This means the array method accepts a callback function and an optional this argument, which determines the value of `thisArg` — unless it’s an arrow function, in which case it ignores `thisArg` because it inherits `this` from the **outer scope**.
ex:
```js
const array =[4,-1,6,8,100,-44,70,-3];
const isPostive = (num)=> num>=0;

console.log(array.findIndex(isPostive));
```
For example, it will print index `0 `since` isPositive` passes the condition for elements `[4, 6, 8, 100, 70]`, but it only returns the index of the first element that satisfies the testing condition.

`findIndex()` is useful when you want to **iterate**through an array while applying a **testing condition** to find the first matching element.

According to MDN, the `indexOf()` method of array instances returns the first index at which a given element can be found in the array, or -1 if it is not present. This means it is `strictly comparing` each element of the array as it iterates through it. You would most likely use this method when you know exactly what `value` you are looking for.
```js
const nums =[5,30,70,5,-5,-60];

console.log(nums.indexOf(5));//will return index 3

```