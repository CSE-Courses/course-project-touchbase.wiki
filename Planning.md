# Tech Stack
Full stack [TypeScript,](https://www.typescriptlang.org/) monorepo managed by [lerna](https://github.com/lerna/lerna)

## Frontend:
[VueJS](https://vuejs.org/) - Core MV* framework (templates, components, etc)

[Vuetify](https://vuetifyjs.com/en/) - Vue Material Design framework (provides Vue components and stylings that comply with Material Design)

[vue-poperty-decorator](https://github.com/kaorun343/vue-property-decorator) (a superset of [vue-class-component](https://github.com/vuejs/vue-class-component)) - Better TypeScript bindings for VueJS component definition, including the ability to define a component through classes and decorators

## Backend:
[Express](https://expressjs.com/) - Core web application framework (listens for HTTP requests and specific URIs, returns an appropriate response)

[Feathers](https://feathersjs.com/) - REST API framework

[Sequelize](https://sequelize.org/) - ORM, integrated with Feathers, allowing for easier database operations (it provides a JS/TS API to working with the DB, but thanks to Feathers, we won't even need to use it often - Feathers will automatically generate API endpoints for us).

[sequelize-typescript](https://github.com/RobinBuschmann/sequelize-typescript) - Improved TypeScript bindings for Sequelize, for example allowing for defining models through classes and decorators

# Plugins:
Each type of resource, including any backend code necessary to fetch data and the frontend representation, will be implemented as a plugin. Example plugins include:
* Google docs
* Google calendar
* Trello