* Introduction | laravel-permission. (n.d.). Spatie. Retrieved May 28, 2022, from https://spatie.be/docs/laravel-permission/v5/introduction
* Saray, A. (2022, February 2). Laravel authorization best practices and tips. Infosec Resources. Retrieved May 28, 2022, from https://resources.infosecinstitute.com/topic/laravel-authorization-best-practices-and-tips/
* Savani, H. (n.d.). Laravel 9 User Roles and Permissions Tutorial. ItSolutionStuff.Com. Retrieved May 28, 2022, from https://www.itsolutionstuff.com/post/laravel-9-user-roles-and-permissions-tutorialexample.html
* websolutionstuff. (2022, February 26). Websolutionstuff. https://websolutionstuff.com/post/laravel-9-user-role-and-permission

## Possible issues
* undefined type Auth. Find answer in this link: https://stackoverflow.com/questions/61865670/undefined-type-auth
* undefined method App\Models\User::getRoleNames(). Follow: https://stackoverflow.com/questions/70503145/laravel-problem-call-to-undefined-method-app-models-usergetrolenames
* undefined type 'DB'
Try `use Illuminate\Support\Facades\DB;` instead of `use DB;`
* Form Class Not Found
1. Run the command: `composer require laravelcollective/html`
1. Add the following line un your config/app.php

`'aliases' => [
    // ...
      'Form' => Collective\Html\FormFacade::class,
      'Html' => Collective\Html\HtmlFacade::class,
    // ...
  ],`
Reference: https://websolutionstuff.com/post/laravel-8-form-class-not-found
