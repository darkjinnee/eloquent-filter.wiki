Instructions for usage
* [Creating Filter](#creating-filter)
* [Filtration](#filtration)

## Creating Filter
To create a filter class, you may use the `make:filter` Artisan CLI command:
```bash
$ php artisan make:filter UserFilter
```

The generated filter class will be placed in the `app/Filters` directory.  
If this directory does not exist, it will be created when you run the `make:filter` command.
```php
namespace App\Filters;

use Darkjinnee\EloquentFilter\EloquentFilter;

/**
 * Class UserFilter
 * @package App\Filters
 */
class UserFilter extends EloquentFilter
{
    /**
     * @param string $name
     */
    public function name(string $name)
    {
        $this->query->where('name', $name);
    }
    
    /**
     * @param string $email
     */
    public function email(string $email)
    {
        $this->query->where('email', $email);
    }
}
```
This class should contain methods for each field by which we are going to filter.  
In our case, the `name(string $name)` and `email(string $email)` methods.

The point is that now we have a separate method for each field and can apply whatever logic we like to form a request.

## Filtration
To use the created filter class, it remains to add as a parameter `UserFilter`  
to the controller method `index()` and call the `filter()` method of the model.
```php
namespace App\Http\Controllers;

use App\Filters\UserFilter;
use App\Models\User;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @param UserFilter $userFilter
     * @return JsonResponse
     */
    public function index(UserFilter $userFilter): JsonResponse
    {
        $users = User::filter($userFilter)->get();
        return response()->json($users);
    }
}
```
