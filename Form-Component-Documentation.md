## Example
Render form
```javascript
<Form
    fields={this.state.formFields}
    submit={this.submitHandler}
    errorMessage={this.state.errorMessage}
    errors={this.state.errors}
    submitHiddenData={false} // whether we include hidden fields in the submission data
    horizontal // if you remove this the layout will become normal
    disabled={this.state.formDisabled} // you can (dynamically) change the disabled status for the Form
>
    <Button color="primary">Submit</Button> // You can add anything inside Form and it will be rendered after the form fields.
</Form>
```
Fields configuration:
```javascript
state = {
    formFields: {
        communityName: {
            inputType: 'text',
            label: 'Community Name',
            validation: {
                required: true,
            },
            inputChanged: newValue => console.log('Input value changed' + newValue),
            inputChangedEvent: event => //return the whole event object instead of the newValue string
            hidden: () => true, // so here it is always hidden but you can set it to be dynamic by accessing your state/props
        }
    }
}
```
Handler callback for form data submission:
```javascript
submitHandler = (event, data) => {
    // event.preventDefault(); this has been done before this callback
    console.log(data);
};
```
Form response data:
```javascript
formResponse: {
    // make this true when you receive an error response, error message will be rendered on the form
    error: false, 
    // you may define a default message and update it when you receive an error response
    message: <div>Something went wrong</div>, 
}
```


## Field Configuration Options
* `inputType`: `string` type of input (see all `type` options for `Input` in https://reactstrap.github.io/components/form/).
* `inputClasses` (optional): [`string`] add any extra class names for the `Input` element.
* `label`: `string` label text.
* `value`: `string` you can set an initial value here or leave empty `' '`.
* `inputChanged`: `(newValue) => {}`. a callback that is called whenever the value of this input field has changed.

For `inputChanged`, one possible use case could be we want to show another field if this field is selected.

* `hidden` (optional): `() => bool`. a callback that should return a boolean to indicate whether this field should be hidden. This is dynamic so it's determined by you not the `Form` Component.

* `validation` (optional): `Object` key (rule name) value (rule config) pairs.

Options for `validation` are extendible and you can use whatever validation rule you wish after you have updated `components/UI/Form/Form.js`.
**Please update this when you have added new validation rules.**

* `elementConfig` (optional): `Object` add any other HTML element attribute you want for the `Input` component. 

For `select` fields, add `options` inside `elementConfig`.

e.g. 
```javascript
elementConfig: {
    options: [
        { value: '', displayValue: 'Select a type' }, // You need a default option to make validation for select work
        {
            value: 'join',
            displayValue: 'Join an Existing Community',
        },
        {
            value: 'create',
            displayValue: 'Create a new Community',
        },
    ],
}
```
* `before` (optional): this can be anything that can be rendered. Add anything you like to be rendered before this field. One use case would add a section title before the first field in the section.
