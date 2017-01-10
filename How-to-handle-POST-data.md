* Create a new form in `forms.py`. Add a method named `to_model`. 
* Create a file in `views/` with an appropriate name.
* Import necessary functions in `views/__init__.py`. 
* Add them to the `urls.py` appropriately.
* On the action method, read the request `POST` data as your form is.
* Then comes the logic part. If form valid, save to db. Otherwise, throw error.

```python
        from betterboy.helpers import response 
        from betterboy.forms import YourForm
        
        data = json.loads(request.body.decode("utf-8"))
        form = YourForm(data)
        if form.is_valid():
            model = form.to_model()

            model.save()
            return response.success()
        else:
            return response.validation_error(form)
```