# Roadmap

OsmSharp is a pretty basic library and has been quite stable so this roadmap isn't very impressive. Most of what OsmSharp is supposed to do is already done.

## Version 5.0.8

_This version is already released https://www.nuget.org/packages/OsmSharp/5.0.8_

## Version 6.0.0

_This version is already released https://www.nuget.org/packages/OsmSharp/6.0.0_

Release notes:

- **[BREAKING]** Moved from floats to double for lat/lon on nodes.
- Full _netstandard_ support.
- Fixed GPX serialization to be culture neutral and fixed GPX serialization date handling. [6c0f144](https://github.com/OsmSharp/core/commit/bb3b491e9c7f87db6aeb1c3ea8297d765b5dd1eb), [bb3b491](https://github.com/OsmSharp/core/commit/ed70796bd8d96a52f67aeac76552242f697f2a68)
- Fixed missing ToSimple() methods. [#28](https://github.com/OsmSharp/core/issues/28)
- Added the option to upload extra root attributes. [3b3e2cc](https://github.com/OsmSharp/core/commit/85e04aec486c81a1deab629165798836ff77966e)
- Added bounds export capabilities.  [9341b61](https://github.com/OsmSharp/core/commit/7bf65dc78308e5bee4fe24edf2c950d36b041704)
- Support changesets with multiple delete, modify or create sections. [#41](https://github.com/OsmSharp/core/issues/41)

## Version 6.1 and beyond

_This is an overview of what is planned, this is a mayor version change so it has breaking changes_

For issues related to this version, check this [milestone](https://github.com/OsmSharp/core/milestone/1)

