There is a transformation layer in VMS for transforming data into an array consistently and including nested relationship with other resource.

The transformation layer includes transformers which are stored in `app/Transformers/`. Each transformer MUST inheritance `League\Fractal\TransformerAbstract` class and implement `transform()` which takes raw data and returns it into an `Array`.

## Creating a transformer

For example, add a `app/Transformers/ProjectTransformer.php` file.

The `ProjectTransformer` inherits `TransformerAbstract` class and implements `transform()`.

```
<?php

namespace App\Transformers;

use League\Fractal\TransformerAbstract;
use App\Project;

class ProjectTransformer extends TransformerAbstract
{
    public function transform(Project $project)
    {
        $item = $project->toArray();

        return $item;
    }
}
```

If you would like to add nested relationship, like the project managers and project hyperlinks.



## Send transformed data as a JSON response