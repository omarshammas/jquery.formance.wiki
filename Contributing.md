Contributions are more than welcome. Together we can make this a solid library and hopefully a friendlier web.

Read how to [setup the project](https://github.com/omarshammas/jquery.formance/wiki/Setup-Project).

## Bugs and Fixes
Each bug should be filed as a separate issue, and each fix should be in a separate pull request. 

## Creating New Fields
Each new field should be submitted in a separate pull request, and please be sure to add the necessary tests. A good example is the `dd_mm_yyyy` field which can be found [here](https://github.com/omarshammas/jquery.formance/blob/master/test/fields/dd_mm_yyyy.coffee) which covers a wide range of formatting and validating scenarios. 

It is important to maintain consistency with the other fields. For example, all date fields have an additional `val` method `$('input.dd_mm_yyyy').formance('val_dd_mm_yyyy');` which returns a js Date object. So if you're contributing a new date field then it should adhere to such an api.

To create your own field formatters and validators, simply add a new file under `src/zfields/` with the name of the field type. It is probably best to look at how the other fields were written before starting your own.

It is important to write tests for the new field to ensure it works as expected. Each field should have a corresponding file under `test/fields/`.