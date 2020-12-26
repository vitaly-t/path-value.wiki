This library was written with significant focus on performance.

Testing [resolvePath] across NodeJS v10 - v15 shows average speed of 4,000,000 resolutions per second.
<br/>This figure becomes 5 times better still when parameterized with an array, and not a string.

Last tested with `path-value` v0.6.4

[resolvePath]:https://github.com/vitaly-t/path-value/blob/main/src/resolve-path.ts#L17
