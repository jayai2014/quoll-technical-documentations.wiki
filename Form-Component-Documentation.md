## Example
Render form
```javascript
<Form
    fields={this.state.formFields}
    submit={this.submitHandler}
    response={this.state.formResponse}
    horizontal // if you remove this the layout will become normal
/>
```
Fields configuration:
```javascript
state = {
    formFields: {
        communityName: {
            inputType: 'text',
            label: 'Community Name',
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


## Configuration Options
* `inputType`: `string` type of input (see all `type` options for `Input` in https://reactstrap.github.io/components/form/)
* `label`: `string` label text
* `value`: `string` you can set an initial value here or leave empty `' '`
* `validation`