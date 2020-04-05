# Unit Testing
Currently we are only doing unit testing to handle functionality of specific components. You can find the tests in the `tests/unit` directory. To run the unit tests, run the command `npm run test:unit`. To run a specific tests, you can run `npm run test:unit -t testname`, where the specific test is found in `testname.spec.js`.

## Adding to the Repository
We expect that you add some unit tests to the directory if you are adding new widgets or new functionalities. Additionally, all the tests must be passing for use to add your content.

## Dependencies
Because we have some dependencies, you will have to add them to most of the tests. We use Vuetify in our application for styling purposes, as well as Vue so make sure you add the lines:

```
import Vue from 'vue';
import Vuetify from 'vuetify';

import {
    mount,
    createLocalVue
} from '@vue/test-utils'
``` 

And in the describe function, add the following lines:

```
let vuetify
beforeEach(() => {
        vuetify = new Vuetify()
    })
```

Adding these lines help with getting rid of warnings.