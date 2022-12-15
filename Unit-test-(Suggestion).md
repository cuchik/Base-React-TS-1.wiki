# Libraries
1. @testing-library
2. jest
# Setup
1. Create `jest.config.js` and `jest.setup.js` to config unit test
# Where do we need to write unit test
1. UI component
2. Redux
	a. Type
	b. Reducer
	c. Actions
	d. Utils
	e. Hooks
3. Api defined
4. Utils
# Example
1. I created util function `applySearch` (it will debounces 300ms, receive `val` and `cb` at params, and call `cb(val`)

```
import  debounce  from  "lodash/debounce";
const  applySearch = debounce((val, cb) => {
  cb(val);
}, 300);
```

2. Then i will create unit test for it
```
import  *  as  sinon  from  "sinon";
import { applySearch } from  "../search"; 

let  clock;
beforeEach(() => {
  clock = sinon.useFakeTimers();
});
afterEach(() => {
  clock.restore();
});
describe("applySearch", () => {
  it("function run after 300ms", () => {
    const  func = jest.fn();
    applySearch("", func);
    expect(func).toHaveBeenCalledTimes(0);
    clock.tick(300);
    expect(func).toHaveBeenCalledTimes(1);
  });
  it("function will not run after 200ms", () => {
    const  func = jest.fn();
    applySearch("", func);
    expect(func).toHaveBeenCalledTimes(0);
    clock.tick(200);
    expect(func).toHaveBeenCalledTimes(0);
  });
});
```

