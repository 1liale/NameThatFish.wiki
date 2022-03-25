## General
* All lines should be 80 characters max.
* Indentations should be 2 spaces (Don't use tabs please).
* String should be wrapped in single quotes ```'```.
* Follow ES6 protocols whenever possible.
* Follow DRY principle. Reuse components where reasonable.
* High cohesion and low coupling (i.e components should have their own stylesheets and group things that are strongly related).

## Naming
* Use the following naming conventions:
    1. folder names are to be in lowercase, each word seperated by '-' (i.e lower-case).
    2. Components and their file names => PascalCase
    3. Regular file names => camelCase
    4. Constants => UPPER_CASE
    5. Variables and functions => camelCase
 
Example:
```js
const MyClass = () => {
  let variable;
  const MY_CONSTANT = 'TEST';

  function foo() {
    // Do private things ;)
  }
}
```

Lastly, when in doubt, refer to [AirBnb style guide](https://github.com/airbnb/javascript/tree/master/react).

## Linting
Eslint is used to enforce style following the AirBnb style guide. 
> If you use VSCode, please install the ESLint and Prettier plugins. The setup instructions can be found [here](https://three29.com/set-up-eslint-and-prettier-for-react-native-projects/). 

## Documentation
* Components should ahve descriptions where necessary.
* Document function parameters where necessary.

## Committing to Github
There isn't a strict commit message requirement, but you should make commit messages descriptive and specific as a rule. We suggest you prepend your commit messages with ```fix:```, ```feat:```, ```refactor:``` etc.   

Rebase when possible on feature branches to remove needless merge commits. We make an exception for large commits and merging of feature branch to master. If you are unsure, stick to merging as rebase _requires_ force pushing, make sure to do this correctly.

* Generally, the pr process for new features follows these steps:
    1. Create a new branch on the remote
    2. ```git fetch <branch>```
    3. ```git rebase origin <branch>```
    4. ```git push origin <branch> --force``` 
    5. Create a PR to master
    6. Brew some coffee and wait for approval
    7. Delete the feature branch after a successful merge 


 