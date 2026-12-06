# Tasks

## 1. Build

- [x] 1.1 the rules by name, place and layout in `lib/local/crawl_rules.dart`
- [x] 1.2 the walk: a repository from the listing, a stat only at the depth limit, the rules in
  place of `skip` and `skipTrees`
- [x] 1.3 default depth 7; PLAN.md's CRAWL setting says so
- [x] 1.4 tests: one stat at the limit; a checkout inside `build`; caches by name, place and
  layout; system folders on another drive

## 2. Verify

Hands-on checks, kept apart from the build steps.

- [ ] 2.1 Repos on the home folder: the console's scan report shows fewer folders visited and a
  shorter time than on `main` with the same depth
- [ ] 2.2 a checkout inside a folder named `build` is listed; nothing inside `bin` or `vendor` is
- [ ] 2.3 with depth 7, the crawl does not stop at the 20,000-folder limit on the home folder
