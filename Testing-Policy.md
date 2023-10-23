# Testing Ploicy
## API
- tested using jests and supertest,
	- E2E tests can be found in the apps/api-e2e/src/api.spec.ts file and executed using the ```yarn run test:integration``` command
	- Unit tests can be found in the libs/api/core/feature/src/lib/api-core-feature.spec.ts file and executed using the ```yarn run test:unit``` command
	- Please note: the API tests are not included in the codecove report, due to configuration problems, however the E2E tests cover 95%+ of the API endpoints (trust me bro)
## Frontend
- testing was done using jest
	- Unit tests can be found in the libs/app/components/src/lib/ folder, each components test is written in the .spec.ts file and executed using the ```yarn run test:frontent-unit``` command

## Links
- Links to testing reports: https://github.com/COS301-SE-2023/Event-Participation-Trends/actions/workflows/test.yml
- Link to codecove: [![codecov](https://codecov.io/gh/COS301-SE-2023/Event-Participation-Trends/graph/badge.svg?token=NCQZ8GPXTG)](https://codecov.io/gh/COS301-SE-2023/Event-Participation-Trends)
	