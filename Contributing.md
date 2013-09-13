Contributions are more than welcome. Together we can make this a solid library and hopefully a friendlier web.

Read this to [setup the project locally](https://github.com/omarshammas/jquery.formance/wiki/Setup-Project).

To create your own field formatters and validators, simply add a new file under `src/zfields/` with the name of the field type. It is probably best to look at how the other fields were written before starting your own.

It is important to write tests for the new field to ensure it works as expected. Each field should have a corresponding file under `test/fields/`.