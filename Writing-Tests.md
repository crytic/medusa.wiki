`medusa`, like echidna, supports both [assertion-mode](https://github.com/crytic/building-secure-contracts/blob/master/program-analysis/echidna/assertion-checking.md) and [property-mode](https://github.com/crytic/building-secure-contracts/blob/master/program-analysis/echidna/how-to-test-a-property.md) testing. 

We will now talk about each mode.

## Writing property tests
Property tests are represented as functions within a Solidity contract whose names are prefixed with a prefix specified by the `testPrefixes` configuration option (`fuzz_` is the default test prefix). Additionally, they must take no arguments and return a `bool` indicating if the test succeeded.
```solidity
contract TestXY {
    uint x;
    uint y;

    function setX(uint value) public {
        x = value + 3;
    }

    function setY(uint value) public {
        y = value + 9;
    }

    function fuzz_never_specific_values() public view returns (bool) {
        // ASSERTION: x should never be 10 at the same time y is 80
        return !(x == 10 && y == 80);
    }
}
```
`medusa` deploys your contract containing property tests and generates a sequence of calls to execute against all publicly accessible methods. After each function call, it calls upon your property tests to ensure they return a `true` (success) status.

> **Note**: `medusa` only deploys smart contracts which do not take arguments in their constructor. If you wish to test a contract which takes arguments, create a contract which inherits from it and satisfies the constructor arguments.

### Testing in property-mode
To begin a fuzzing campaign in property-mode, you can run `medusa fuzz` or `medusa fuzz --config [config_path]`.
> **Note**: Learn more about running `medusa` with its CLI [here](./Command-Line-Interface.md).

Invoking this fuzzing campaign, `medusa` will:
- Compile the given targets
- Start the configured number of worker threads, each with their own local Ethereum test chain.
- Deploy all contracts which contain no constructor arguments to each worker's test chain.
- Begin to generate and send call sequences to update contract state.
- Check property tests all succeed after each call executed.

Upon discovery of a failed property test, `medusa` will halt, reporting the call sequence used to violate any property test(s):
```
[FAILED] Property Test: TestXY.fuzz_never_specific_values()
Test "TestXY.fuzz_never_specific_values()" failed after the following call sequence:
1) TestXY.setY([71]) (gas=4712388, gasprice=1, value=0, sender=0x2222222222222222222222222222222222222222)
2) TestXY.setX([7]) (gas=4712388, gasprice=1, value=0, sender=0x3333333333333333333333333333333333333333)
```

## Writing assertion tests
Although both property-mode and assertion-mode try to validate / invalidate invariants of the system, they do so in different ways. In property-mode, `medusa` will look for functions with a specific test prefix (e.g. `fuzz_`) and test those. In assertion-mode, `medusa` will try to break `assert` statements in any  _state-changing function_ in the target system. In fact, you can also enable `medusa` to break assertions in `pure`/`view` functions as well (see the [Project Configuration](./Project-Configuration.md#fuzzing-configuration) wiki page). 

```solidity
contract TestContract {
    uint x;
    uint y;

    function setX(uint value) public {
        x = value;

        // ASSERTION: x should be an even number
        assert(x % 2 == 0);
    }
}
```

During a call sequence, if `setX` is called with a `value` that breaks the assertion (e.g. `value = 3`), `medusa` will treat this as a failing property and report it back to the user.

### Testing in assertion-mode
To begin a fuzzing campaign in assertion-mode, you can run `medusa fuzz --assertion-mode` or `medusa fuzz --config [config_path] --assertion-mode`.
> **Note**: Learn more about running `medusa` with its CLI [here](./Command-Line-Interface.md).

Invoking this fuzzing campaign, `medusa` will:
- Compile the given targets
- Start the configured number of worker threads, each with their own local Ethereum test chain.
- Deploy all contracts which contain no constructor arguments to each worker's test chain.
- Begin to generate and send call sequences to update contract state.
- Check to see if there any failing assertions after each call executed.

Upon discovery of a failed assertion, `medusa` will halt, reporting the call sequence used to violate any assertions:
```
Fuzzer stopped, test results follow below ...
[FAILED] Assertion Test: TestContract.setX(uint256)
Test for method "TestContract.setX(uint256)" failed after the following call sequence resulted in an assertion:
1) TestContract.setX([102552480437485684723695021980667056378352338398148431990087576385563741034353]) (block=2, time=4, gas=12500000, gasprice=1, value=0, sender=0x1111111111111111111111111111111111111111)
```

## Testing with both modes
Note that we can run both assertion-mode and property-mode together at the same time! In fact, `medusa fuzz --assertion-mode` will run both modes at the same time, since property-mode is enabled by default. Please review the [Project Configuration](./Project-Configuration.md) wiki page and the [Project Configuration Example](/Example-Project-Configuration-File.md) for more information.

```solidity
contract TestContract {
    function failing_assert_method(uint value) public {
        // ASSERTION: We always fail when you call this function.
        assert(false);
    }

    function fuzz_failing_property() public view returns (bool) {
        // ASSERTION: fail immediately.
        return false;
    }
}
```

Invoking a fuzzing campaign with `medusa fuzz --assertion-mode` (note both modes are enabled), `medusa` will:
- Compile the given targets
- Start the configured number of worker threads, each with their own local Ethereum test chain.
- Deploy all contracts which contain no constructor arguments to each worker's test chain.
- Begin to generate and send call sequences to update contract state.
- Check to see:
    - If property tests all succeed after each call executed.
    - If there any failing assertions after each call executed.