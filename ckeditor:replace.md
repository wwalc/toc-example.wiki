The CKEditorReplaceTag is used to call JavaScript [CKEditor.replace](http://docs.ckeditor.com/#!/api/CKEDITOR-method-replace) method which replaces specified textarea element on JSP. The textarea is identifiable by id or name which is passed as one of attributes of this tag.

The CKEditorReplaceTag has one specific attribute which is named replace and points to id or name attribute of textarea element which editor will replace.

It is also worth mentioning that value of this attribute will become editor instance name (because it points to id/name of textarea).

```
<textarea cols="80" id="textarea_id" name="editor1" rows="10">Sample text</textarea>
<ckeditor:replace replace="textarea_id" basePath="/ckeditor/" />
```