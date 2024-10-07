Feedback of the `tinkering` branch of <https://github.com/ZsakaiBalint/integration-node-library>,
commit hash 7a95faa91efef5630752f560ecd552b762b53e8c.

The review has been performed by Markus Zehnder of Unfolded Circle ApS, September 30, 2024.

Important: the listed issues and questions are not tailored to the level of experience of the developer, but to our
internal quality standards and own understanding of the technology. This should also show what kind of feedback to
expect, when working together in a team.

We are fully aware, that the initial task was to only convert a few classes to TypeScript as a proof-of-concept.
Also, that Bálint is not a TypeScript expert. 

## Your questions

> I ran the dockerized Remote-Core Simulator, but I was unable to figure out how I can test the integration-node-library using that.

Unfortunately you didn't contact us, we could have helped you setting it up.

> If you prefer we could work on a continuous deployment workflow using github actions.

GitHub actions are already defined for running tests, checking code format & linting.
If you mean publishing to NPM with "deployment workflow": this library is not yet published to the NPM registry,
but it's planned for the near future. An automated solution is preferred, likely with a GitHub action, since we use it
for most of our other projects.

## Review

### General Runtime

High level tests if the defined scripts in package.json are working:

- `npm run build` works, no warnings or errors
- `npm run test` works
- `npm run format` to format all source files with `prettier` is partially working: ** *iss-1* **
    - The format script in package.js was adapted for .ts files
    - `index.ts` file project file is missing!
    - Checked-in files were not formatted. Running `npm run format` changed 24 files
    - Note: GitHub actions in forked repository are not active. This would have generated a build error at code check-in.
- `npm run lint` linting checks with prettier (if all source files are formatted) and eslint: ** *iss-2* **
    - The lint script in package.js was adapted for .ts files
    - `index.ts` file in project root is missing!
    - Running `npm run lint` results in numerous errors.
        - The error "The keyword 'enum' is reserved" indicates that eslint is not configured for TypeScript
        - eslint doesn't exclude ./dist directory
        - Quick-fix found with Google (not sure if that's fully correct):
            - Install missing packages: `npm install @typescript-eslint/parser @typescript-eslint/eslint-plugin  --save-dev`
            - Configure `.eslintrc.json`: "parser": "@typescript-eslint/parser"
        - Running `eslint . --ext .js,.jsx,.ts,.tsx --ignore-pattern "dist/"`  returns over 400 problems.
            - no-unused-vars can likely be deactivated since it is a library providing objects / enums to clients which it doesn't use itself
            - Others like prefer-const, import/no-duplicates,  object-shorthand, etc. must be fixed
    - Note: GitHub actions in forked repository are not active. This would have generated a build error at code check-in.

A common code format on agreed formatting rules are important to us, especially if multiple people are working together.
It makes code review and code merging much easier. Modern IDEs can be configured to automatically format source files
whenever they are saved, freeing the developer from this manual task.

Linting ensures that common mistakes are caught early and increases code quality. Modern IDEs allow auto-fixing for many
linter issues.


### Project Setup and Configuration

- Why is `uc-integration-api` listed under dependencies in package.json? ** *iss-3* **
- README files not adapted to TypeScript: instructions on how to use the TypeScript library are missing. ** *iss-4* **
  For example in the referenced Global Cache integration: https://github.com/unfoldedcircle/integration-globalcache
    - README.md
        - How can the converted TypeScript library be used in a Node.js project which also uses TypeScript?
        - Can the TypeScript library still be used in a non-TypeScript project, or is this no longer possible?
            - Is using a `prepare` script still the way to go as described in
              https://blog.jim-nielsen.com/2018/installing-and-building-an-npm-package-from-github/ ?
            - Or is it required to separate the TS information from the JavaScript files?
    - examples/README.md
        - How can the examples be run?
- ES module target is set to ES6, which is a safe default but rather old. ** *iss-5* **
    - Can we use newer versions like es2022 or are there any drawbacks?
    - Target runtime is specified in package.json: node >=16.18.0

Notes:
- Project uses tsc for TypeScript compilation.
    - tsc is provided by typescript package
    - We used tsx in our OTA server project and weren't aware that it doesn't perform type checking. Thanks for using tsc :-) 

### Source Code

- Question about JSDoc with TypeScript:
    - Are type definitions in JSDoc still required or recommended with TypeScript? ** *iss-6* **
It seems redundant and will most likely get out of sync fast.
- https://github.com/ZsakaiBalint/integration-node-library/blob/tinkering/lib/entities/entity.ts ** *iss-7* **
    - Most assert statements with typeof tests are no longer required with TypeScript.  
      E.g. https://github.com/ZsakaiBalint/integration-node-library/blob/7a95faa91efef5630752f560ecd552b762b53e8c/lib/entities/entity.ts#L73
    - Commented out code blocks must either have a description why they are commented out (only for good reasons) or better just removed.
https://github.com/ZsakaiBalint/integration-node-library/blob/7a95faa91efef5630752f560ecd552b762b53e8c/lib/entities/entity.ts#L85-L91
- lib/entities/media_player.ts ** *iss-8* **
    - attributes has invalid type definition!
https://github.com/ZsakaiBalint/integration-node-library/blob/7a95faa91efef5630752f560ecd552b762b53e8c/lib/entities/media_player.ts#L205
Entity attributes are not a string -> string map / record. Only the key is a string and the value can be number, string, boolean, array, …
See also constructor documentation in .js file with a link to the documentation.
    - This should have been caught in the test/media_player.test.ts unit test: 
https://github.com/ZsakaiBalint/integration-node-library/commit/005fd91ccdaa1c666855e00c87181fa68728b322#diff-7e75fcd83b8107ea8ac224f1397ffb951709cea32d8e1c8c892ce0b9da66281cR49
        - shuffle was defined as boolean, but was changed into a string!
        - volume was defined as a number, but was changed into a string!
    - In climate.ts, cover.ts, light.ts, remote.ts, sensor.ts, switch.ts this was done correctly with
      "attributes?: Map<string, any> | Record<string, any>;"
- lib/entities/remote.ts / ui.ts ** *iss-9* **
    - Most assert statements with typeof tests are no longer required with TypeScript.  
      E.g. https://github.com/ZsakaiBalint/integration-node-library/blob/7a95faa91efef5630752f560ecd552b762b53e8c/lib/entities/remote.ts#L85-L93
- Example examples/simulated-light/light.ts doesn't work ** *iss-10* **
    - tsc light.js fails
- Not using defined source code format defined with prettier. See `npm run format` above. ** *iss-11* **
    - For example: double quotes must be used
