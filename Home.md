Welcome to the NinjaTrader8_UnitTests wiki!

# NinjaTrader8_UnitTests
## Experiment to devise a means to unit test NinjaScript
(NinjaScript, please see https://ninjatrader.com/support/helpGuides/nt8/en-us/ninjascript.htm)

NinjaTrader (https://ninjatrader.com/Build) is an excellent platform for coding algorithmic strategies.

However, frustratingly, NinjaScript cannot be coded according to Test Driven Development methodologies; it cannot be used with standard unit testing frameworks. To unit test NinjaScript with say MSTest, knowledge of how to instantiate a Strategy or Indicator object is required for mocking of certain objects. This information is hidden in the NinjaTrader proprietary codebase, and so is unavailable to the public.

This repository is an attempt to experiment with a possible approach to "unit testing" NinjaScript. The "unit testing" is achieved by running the NinjaScript code under development regularly on a chart (with at least one bar), so that the OnBarUpdate method can be used to call the test code. Please see the code and ping me if it is not obvious what I am trying to do...

At present, the approach can handle testing certain code patterns, but not others. For example, it cannot handle testing code that uses say objects like indicators that should be mocked. 

Anyone have any ideas how to deal with this? All contributions welcome!

Thanks!

Ben

PS Please see this post, too https://ninjatrader.com/support/forum/forum/ninjatrader-8/add-on-development/1035646-unit-testing