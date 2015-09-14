Welcome to the RainMeterWebApiCache wiki!

The purpose of this project is to write a plug in to perform WebApi calls that will cache its results for a period of time for a desktop widget program called [RainMeter](https://github.com/rainmeter/rainmeter).  This is needed for web APIs that have rate limits.  The example that I'm working from is the Eve Online API.  There is a cache time returned on calls that should indicate to consumers that they should not call the same API for the specified amount of time.

There are some nuances to the reasoning behind this, but the general idea is that the caller (RainMeter measures in this case) need to use cached data during this time window specified by the API.

WebParser.dll is a good start, but lets see if we can make it better.

[Architectural Notes](https://github.com/howaldmg/RainMeterWebApiCache/wiki/Architectural-Notes)

[RainMeter C# Plugin API](https://github.com/rainmeter/rainmeter-plugin-sdk/wiki/C%23-plugin-API)