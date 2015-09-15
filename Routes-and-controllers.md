1. Go to branch `step_1`

    ````
$ git checkout step_1
    ````

2. Edit the file `HTTP/routes.php` adding the next lines. The following code just adds a basic string to a new path called **/v1/startup**.

    ````
Route::get('/v1/startup', function() {
    return 'Hello world!';
});
    ````
And proceed, then continue to your browser `http://localhost:5000/laravel/public/v1/startup`.

3. Now, for a more advanced set of routes, Laravel has something called `resource` and what it does is create a whole set of routes for the CRUD of a model using a controller. First, lets create a **UserController**.

    ````
$ php artisan make:controller UserController
    ````
It will create a new file `HTTP/Controllers/UserController.php` open it and add the following code inside the **index** method.

    ````
return ['name' => 'Foo', 'last_name => 'bBar', 'email' => 'test@test'];
    ````

And finally, add the controller to the route logic, proceed to edit the `routes.php` again adding the following.

    ````
Route::resource('/v1/user', 'UserController');
    ````

It will add some new routes and you can see it using

    ````
$ php artisan route:list
    ````