# Sharing features between Code Editor...

A good `Code Editor` for a `given language` (Java, JSON, XML, etc) must provide several features like:

 * `completion`, `hyperlink`, `hover`, `validation`
 * and `syntax highlighting`

Since several years, each Code Editor have implemented those features for each language. Today the strategy for a Code Editor is to `share those features` with other Code Editor by supporting
[Language Server Protocol (LSP)](https://langserver.org/) : completion, hyperlink, hover, validation for a given language are managed with a language server. The Code Editor is the client which consumes the language server. 

[Atom](https://atom.io/), Eclipse IDE (with [LSP4E](https://projects.eclipse.org/projects/technology.lsp4e)), [Sublime Text](https://www.sublimetext.com/), [VSCode](https://code.visualstudio.com/) are Code Editor samples which support LSP.

But what about `syntax highlighting` (as LSP doesn't support it), how to share `syntax highlighting` between Code Editor?

# Syntax HighLighting - TextMate

The [TextMate MacOS editor](https://macromates.com/) uses [TextMate grammar](https://manual.macromates.com/en/language_grammars) to support `syntax highlighting` in her editor. A  
[TextMate grammar](https://manual.macromates.com/en/language_grammars) is a simple file which describes a language grammar with advanced RegExp.

A lot of Code Editor have the capability to consume a [TextMate grammar](https://manual.macromates.com/en/language_grammars) to support `syntax highlighting` like [Atom](https://atom.io/), [Sublime Text](https://www.sublimetext.com/), [VSCode](https://code.visualstudio.com/) 

# What is TM4E?

[TM4E](https://projects.eclipse.org/projects/technology.tm4e) is the `TexMate support for Eclipse IDE`, it gives the capability to:

 * consume a [TextMate grammar](https://manual.macromates.com/en/language_grammars) to support `syntax highlighting` in any Eclipse Editor.
 * consume a language configuration to support other features like `matching bracket`, `auto close`, `on enter` support.

# TM4E - TextMate grammar 

Once you have find a TextMate grammar file for your language, you can consume it inside Eclipse IDE with TM4E with 2 means:

 * user preferences.
 * plugin development.

Imagine you wish to have syntax highlighting for Shell Script of your test.sh file:

```sh
#!/bin/csh
echo compiling...
cc -c foo.c
cc -c bar.c
cc -c qux.c
cc -o myprog foo.o bar.o qux.o
echo done.
```

You can download [Shell-Unix-Bash.tmLanguage](https://raw.githubusercontent.com/textmate/shellscript.tmbundle/master/Syntaxes/Shell-Unix-Bash.tmLanguage)

## User preferences

Here steps to follow to consume the shell TextMate grammar:

 * register content type of `*.sh` files:

![Register User TextMate Grammar](images/tm4e/RegisterContentType.png)

 * register TextMate grammar of `*.sh` files:

![Register User TextMate Grammar](images/tm4e/RegisterUserTextMateGrammar.png)

Now you can open your sh file with Generic Text Editor and you should see:

![Generic Editor](images/tm4e/GenericEditor.png)

## Plugin development

### grammars

Support XML TextMate language grammar (`*.plist` and `*.tmLanguage` files) and JSON TextMate language grammar (VSCode like).
 
```xml
<extension
      point="org.eclipse.tm4e.registry.grammars">
   <grammar
   		scopeName="source.json"
        path="./syntaxes/JSON.tmLanguage" >
   </grammar>      
   <scopeNameContentTypeBinding
         contentTypeId="org.eclipse.languageserver.languages.json"
         scopeName="source.json">
   </scopeNameContentTypeBinding>
</extension>
```

#### External grammar injection

You can inject external grammar injection with the `org.eclipse.tm4e.registry.grammars` extension point. Take a sample with TypeScript and Angular which defines:

 * HTML content inside `@Component/template`
 * CSS content inside `@Component/styles`

A `plugin A` can provide `TypeScript grammar` like this:

```xml
<extension
      point="org.eclipse.tm4e.registry.grammars">
  <grammar
  		scopeName="source.ts"
        path="./syntaxes/TypeScript.tmLanguage.json" >
  </grammar>
</extension>
```

And colorization is like this:

![Angular Editor Without Injection](images/AngularEditorWithoutInjection.png)

A `plugin B` can inject grammar to existing `TypeScript grammar` to support HTML & CSS syntax coloration for `@Component/template`/`@Component/styles` with `injection` extension point:

```xml
<extension
      point="org.eclipse.tm4e.registry.grammars">
  	<injection scopeName="template.ng" injectTo="source.ts"/>
  	<injection scopeName="styles.ng" injectTo="source.ts"/>
</extension>
```

And colorization is like this:

![Angular Editor With Injection](images/AngularEditorWithInjection.png)

### themes

TM4E provides several default themes (Light, Dark) which is linked to the Eclipse Appearance

But you can define your own theme like this:

```xml
<extension
      point="org.eclipse.tm4e.ui.themes">
   <theme
         id="org.eclipse.tm4e.ui.themes.MyTheme"
   		 name="MyTheme"
         path="./themes/MyTheme.css" >
   </theme>
</extension>
```

## TMPresentationReconclier

TM4E provides the TMPresentationReconclier.

Here a quick recipe to consume a textMate grammar with your editor. The following sample is for a Freemarker editor:

 * defines a content type for your file:

```xml
<extension
     point="org.eclipse.core.contenttype.contentTypes">
  <content-type
        base-type="org.eclipse.core.runtime.text"
        file-extensions="ftl"
        id="org.eclipse.tm4e.samples.freemarker"
        name="Freemarker"
        priority="normal">
  </content-type>
</extension>  
```

 * register your TextMate grammar and bind it with your content type:
 
 ```xml
<extension
      point="org.eclipse.tm4e.core.grammars">
   <grammar
       scopeName="text.html.ftl"
       path="./syntaxes/ftl.tmLanguage" >
   </grammar>      
   <scopeNameContentTypeBinding
         contentTypeId="org.eclipse.tm4e.samples.freemarker"
         scopeName="text.html.ftl">
   </scopeNameContentTypeBinding>
</extension>
```

## With TextEditor

```java
package org.eclipse.tm4e.samples.freemarker;

import org.eclipse.jface.text.presentation.IPresentationReconciler;
import org.eclipse.jface.text.source.ISourceViewer;
import org.eclipse.jface.text.source.SourceViewerConfiguration;
import org.eclipse.tm4e.ui.text.TMPresentationReconciler;

public class FreemarkerViewerConfiguration extends SourceViewerConfiguration {

	@Override
	public IPresentationReconciler getPresentationReconciler(ISourceViewer viewer) {
		// Defines a TextMate Presentation reconcilier
		return new TMPresentationReconciler();
	}

}
```

```java
package org.eclipse.tm4e.samples.freemarker;

import org.eclipse.ui.editors.text.TextEditor;

public class FreemarkerEditor extends TextEditor {

	public FreemarkerEditor() {
		setSourceViewerConfiguration(new FreemarkerViewerConfiguration());
	}
}
```

* define your editor and bind it with your content type:
 
 ```xml   	
<extension
      point="org.eclipse.ui.editors">
   <editor
         name="Freemarker Editor"
         icon="icons/freemarker.png"
         class="org.eclipse.tm4e.samples.freemarker.FreemarkerEditor"
         id="org.eclipse.tm4e.samples.freemarker.FreemarkerEditor">
         <contentTypeBinding
               contentTypeId="org.eclipse.tm4e.samples.freemarker">
         </contentTypeBinding>
   </editor>
</extension> 
``` 

## With GenericEditor

```xml
<extension
      point="org.eclipse.ui.genericeditor.presentationReconcilers">
   <presentationReconciler
         class="org.eclipse.tm4e.ui.text.TMPresentationReconciler"
         contentType="org.eclipse.tm4e.samples.freemarker">
   </presentationReconciler>
</extension>
```

### Extension Point

# TM4E - Language configuration





