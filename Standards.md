# Coding and architectural standards

## Architecture

1. **Do not write** into shared Stores from other modules. If you share some Store, you should only write to it from it's home Module.

2. Keep 'main' module as small as possible. It's for globally shared data only. Move every page inside it's own module. When switching pages you should loose page data. Think of 'main' module Stores with cookies analogy.

3. Prefer sharing data with Module's `initial_data` over sharing Stores.

4. Try share dependencies and `initial_data` as minimum as possible.

5. Use `_.clone()` in Views. Views can spoil data stored in Stores. When you do MyStore.getSomeObject() you actually get a link to that object.

6. Module's `initial_data` is **shallow** cloned. If you will modify objects deep inside `Module.props.initial_data`, you possibbly modify data is some Store, which will break the app.