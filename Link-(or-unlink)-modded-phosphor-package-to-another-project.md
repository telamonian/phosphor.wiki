# To link:

1. Build phosphor
    - run `yarn build` at top level
2. Register a link to the modded packaged
    - navigate to `packages/<package-of-interest>` and run `yarn link`
3. Link modded package in other project
    - navigate to dir above `packages` in the other project, then run `yarn link @phosphor/<package-of-interest>`

# To unlink:

1. Unlink modded package in other project
    - navigate to dir above `packages` in the other project, then run `yarn unlink @phosphor/<package-of-interest>`
2. Reinstall original version of package in the other project
    - run `yarn install --check-files`

Regardless of what other phosphor packages you link, you'll probably also need to link in `@phosphor/messaging` as well. This is due to the `MessageLoop` singleton that `messaging` provides

