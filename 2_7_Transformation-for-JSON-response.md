There is a transformation layer in VMS for transforming data into an array consistently and including nested relationship with other resource.

The transformation layer includes transformers which are stored in `app/Transformers/`. Each transformer MUST inheritance `League\Fractal\TransformerAbstract` class and implement `transform()` which takes raw data and returns it into an `Array`.

## Creating a transformer

## Send transformed data as a JSON response