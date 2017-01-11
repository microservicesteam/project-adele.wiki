1. Commit into Feature Branch -> CI without deployment
2. Merge into master ->  CI + CD to Dev
3. Nightly build at 3.00 am on Dev 
if everything is green
 -> Artifacts: BOM, Config
 -> Updated Maven version with current date 
 -> Deploy to Prod 

Facts
 - CI (tests included integration/contract tests)
 - We have two environments: DEV, PROD
 - CD = we always works with feature toggles 
 - Rollback on PROD is a manual step
 
 Pipelines/Jobs on Go
 - For every feature branch
 - For every master
 - Nightly build
 - Manual PROD deployment (in case of hot fixes)
 
 Features
 - We work with feature toggles
 - Feature switch is configured on Common profile (in order to avoid lot of switches between services)
 - Nightly build runs tests with DEV profile (all completed features = true)
 - Nightly build runs tests with PROD profile (latest prod config feature setup)
 - Nightly build runs tests with WANNA_BE_PROD profile (next prod setup setup)
 - PROD profile is editable only by merging WANNA_BE_PROD profile into PROD
 - Feature is false (only locally could be true) until development is done
 - Once development is done Feature is set true on DEV