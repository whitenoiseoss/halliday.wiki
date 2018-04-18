# `halliday` Roadmap
Here you can find planned features as well as a roadmap for how those features are coming along. Releases happen in publishes, with Publish 1 being synonymous with MVP, and Publish 2 containing the next group of high priority changes/fixes, and so on.

**Key:**
 - ✔️ Complete/Good standing
 - 〽️ In progress/started
 - ❌ Cancelled/removed
 - ⭕️ Troubleshooting
 - 📚 Researching
 - 🅿️ Parked/Blocked

# Publish 1
Check out the [Publish 1 Tasks](https://github.com/whitenoiseoss/halliday/projects/1) board for a more detailed look at the progress. Or, follow the links in the roadmap below to the individual issues.

## Table of Contents
1. [Core Features][1]
2. [Development Goals][2]
3. [Roadmap][3]

[1]: https://github.com/whitenoiseoss/halliday/wiki/Roadmap#core-features
[2]: https://github.com/whitenoiseoss/halliday/wiki/Roadmap#development-goals
[3]: https://github.com/whitenoiseoss/halliday/wiki/Roadmap#roadmap

## Core Features
 - [x] Robust and flexible [ECS][4] implementation
 - [ ] Observer (Pub/Sub) implementation for Events
 - [x] JavaScript scripting engine / scriptable core
 - [ ] WebSocket server and JSON serialization
 - [ ] Starter for your own [Goji][5] API
 - [ ] Full, stateless authentication system for API

## Development Goals
 - [ ] CircleCI integration
 - [ ] Go Dep integration
 - [ ] Full test coverage

[4]: https://github.com/whitenoiseoss/halliday/wiki/ECS
[5]: http://goji.io/

## Roadmap

### Publish 1 (10 April 2018 - 10 October 2018)
| Goal | Issue           | Status | Notes |
| ------------- |:-------------:|:-----:|:----|
| ECS implementation | [Issue](https://github.com/whitenoiseoss/halliday/issues/1) | 95% :heavy_check_mark: | Done; tested; in enhancements stage |
| Observer System | [Issue](https://github.com/whitenoiseoss/halliday/issues/2) | 10% 〽️ | Going smoothly |
| Scripting Engine | [Issue](https://github.com/whitenoiseoss/halliday/issues/3) | 75% :heavy_check_mark: | Engine in place; need to code safety around it |
| WebSocket Server | [Issue](https://github.com/whitenoiseoss/halliday/issues/4) | 50% ⭕️ | Have one; needs updating |
| JSON Serialization | N/A | 0% 🅿️ |
| API Starter | N/A | 0% 🅿️ |
| Authentication System | [Issue](https://github.com/whitenoiseoss/halliday/issues/5) | 90% 〽️ | Looking good |
| Development Goals | N/A | 0% 🅿️ |