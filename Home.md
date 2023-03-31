Welcome to our wiki!

## FAQ about Medusa

**Why create a new fuzzer if Echidna is already a great fuzzer?**

With Medusa, we are exploring a different EVM implementation and language for our smart contract fuzzer. While Echidna is already doing an amazing job, Medusa offers the following advantages: 
  * It is written in Go, easing the maintenance and allowing the creation of a native API for future integration into other projects. 
  * It uses geth as a base, ensuring the EVM equivalence. 

**Should I switch to Medusa right away?**

We do not recommend switching to Medusa until it is extensively tested. However we encourage you to try it, and [let us know your experience](https://github.com/trailofbits/medusa/issues). In that sense, Echidna is our robust and well tested fuzzer, while Medusa is our new exploratory fuzzer. [Follow us](https://twitter.com/trailofbits/) to know when Medusa is more mature. 

**All the previous available documentation from [secure-contracts.com](https://secure-contracts.com/) will apply to Medusa?**

In general, yes. All the information on testing approaches and techniques will apply for Medusa. There are, however, different configuration options names and a few missing or different features in Medusa from Echidna that we will fix over time. 


## Project Configuration
Learn more about `medusa`'s project configuration and how to set it up [here](https://github.com/trailofbits/medusa/wiki/Project-Configuration)!
## Command Line Interface 
Learn more about how to use `medusa`'s CLI [here](https://github.com/trailofbits/medusa/wiki/Command-Line-Interface)!
## Writing Tests
Learn more about how to write and test your code in property-mode and assertion-mode [here](https://github.com/trailofbits/medusa/wiki/Writing-Tests) 
