# How to create a working plugin version from the repo

## Master

* Clone the repo
* Run `composer install`

## Branch V2

* Clone the repo and switch to the V2 branch
* Run `composer install`
* Run `npm install`
* Run `npm run build:prod`

If you are developing, you can replace the last step with:
* Run `npm run build:dev`

To create a deployable zip:
* Run `npm run zip`
