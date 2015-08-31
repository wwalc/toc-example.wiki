Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

##### Example &ndash; Replacing All Textarea Elements

```
<textarea id="editor1" name="editor1">Sample text</textarea>
<textarea id="editor2" name="editor2">Sample text</textarea>
<ckeditor:replaceAll basePath="/ckeditor/" />
```
## Tag Attributes

`ckeditor:replaceAll` supports all [[Common Tag Attributes|Integration:-Java-Tags#tag-attributes]].

The following table presents additional supported attributes.

| Attribute     | Required      | Description  |
| ------------- |:-------------:| -----:|
| [`className`](#className)      | No           | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. |

### className

Contains name of CSS class held by textarea elements which editor should replace.

##### Example &ndash; Replacing Textarea Elements with Given Class Name 

```
<textarea id="editor1" name="editor1" class="ckeditor">Sample text</textarea>
<ckeditor:replaceAll basePath="/ckeditor/" className="ckeditor/" />
```
