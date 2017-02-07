# Work In Progress
[QuickForm2 Migration Advise] (http://pear.php.net/manual/en/package.html.html-quickform2.qf-migration.php)

## 7th Feb 2017
Day off - my birthday - yeah - maybe

## 6th Feb 2017
### Git Repository Setup
* [Repository] (https://github.com/Mukudu/moodle-quickforms2/) - only dealing with Moodle 3.2 branch

### Dev Server Setup
* [Development Server] (http://moodleqf2.mukudu-dev.net/) - where I can break stuff

### QuickForms2 Setup
Realised that to get QF2, need to update Pear libraries including HTML::Common -> HTML::Common2.  Other Pear libraries in use are : 

**Auth::RADIUS**

_Hacked Notes:_

1/ Changed static call to correct alternative (MDL-38373):
    - From: PEAR::loadExtension('radius'); (in global scope)
    - To: $this->loadExtension('radius'); (in constructor)

2/ Upgraded to version 1.1.0 (see MDL-51523).
   Changes made to the lib/pear/Auth/RADIUS.php file that was downloaded.
    - Added "require_once('PEAR.php')".
    - Changed the 'Auth_RADIUS' class so that it extends the 'PEAR' class.
    - Changed the function 'loadExtension' to public.

**Crypt::CHAP**

_Hacked Notes:_

MDL-52285 - made all constructors PHP7 compatible

Additionally **PEAR** libraries have been modified : 

__Changed constructors in classes PEAR and PEAR_ERROR to be _construct(). This has
been already changed upstream in 1.10.0, remove this line after upgrade.__

Likely that this will be replicated in new files.

### QuickForm Hacks
* MDL-20876 - replaced split() with explode() or preg_split() where appropriate
* MDL-40267 - Moodle core_text strlen functions used for range rule rule to be utf8 safe.
* MDL-46467 - $mform->hardfreeze causes labels to loose their for HTML attribute
* MDL-52081 - made all constructors PHP7 compatible
* MDL-52826 - Remove onsubmit events pointing to the global validation functions and script tag moved after the HTML
* MDL-50484 - _getPersistantData() returns id with _persistant prefixed to element id.
* MDL-55123 - corrected call to non-static functions in HTML_QuickForm to be PHP7.1-compliant

### Migration Attempt 
* Replace lib/pear folder contents with updated PEAR libraries
* Replaced Tableless libraries with QuickForm2 - in lib/formslib.php

* * HTML_QuickForm_DHTMLRulesTableless -> HTML_QuickForm2
* * HTML_QuickForm_Renderer_Tableless -> HTML_QuickForm2_Renderer

* Call to HTML::Common in MoodleQuickForm::__construct() replaced with HTML::Common2 call

* Attempt run - login OK but errors:

* * PHP Strict Standards:  Declaration of **MoodleQuickForm::addRule()** should be compatible w
ith HTML_QuickForm2_Node::addRule($rule, $messageOrRunAt = '', $options = NULL, $runAt = HTML_QuickForm2_Rule::SERVER) in /mnt/data/www/moodleqf2/html/lib/formslib.php
* * PHP Fatal error:  Declaration of **MoodleQuickForm_Renderer::renderElement()** must be comp
atible with HTML_QuickForm2_Renderer::renderElement(HTML_QuickForm2_Node $element) in /mnt/data/www/moodleqf2/html/lib/formslib.php

* Split all classes out of lib/formslib.php - as per coding standard and to make life easier

* * class moodleform -> lib/form/moodleform.php

* * class MoodleQuickForm -> lib/form/moodlequickform.php

* * class MoodleQuickForm_Renderer -> lib/form/moodlequickform_renderer.php

* * class MoodleQuickForm_Rule_Required -> lib/form/moodlequickform_rule_required.php

Done for The Day



