When the textAngular directive is compiled, it replaces the element it was invoked on as follows:
```html
<text-angular name="htmlcontent" ng-model="htmlcontent" ta-text-editor-class="textEditorClass" ta-html-editor-class="htmlEditorClass"></text-angular>
```
Is replaced with:
```html
<div text-angular="text-angular" name="htmlcontent" ng-model="htmlcontent" class="ta-root">
  <div class="ta-toolbar btn-toolbar">...</div>
  <div contenteditable="true" class="ta-text ta-editor htmlEditorClass">
    ...(This is a WYSIWYG view)
  </div>
  <pre contenteditable="true" class="ta-html ta-editor textEditorClass">
    ...(This is the view that shows the HTML tags)
  </pre>
  <input type="hidden" style="display: none;" name="htmlcontent" value="...">
</div>
```
(Note that if you do not specify the optional name tag then the hidden input will not exist).

The important options here are the two attributes on the original tag: ta-text-editor-class and ta-html-editor-class. These are two of several pass-through class attributes that allow you to change the classes applied on an editor by editor basis.

To change these classes across all textAngular instances see Setting Defaults