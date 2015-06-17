Im Modul **RedmineSocialExtends** werden bestehende Modell-Klassen und Controller-Klassen von Redmine zur Laufzeit um weitere Funktionalitäten ergänzt. Alle Erweiterungen befinden sich im Projektverzeichnis **escience/plugins/redmine\_social/lib/redmine\_social**. Ausnahme hiervon bildet *patch_pagination.rb*, welches nicht zum *RedmineSocialExtends* gehört.

# Inhaltsverzeichnis
* [Ablaufbeschreibung init.rb](#ablaufbeschreibung-init-rb)
* [User](#user)
* [UsersController](#userscontroller)
* [AppointmentsController](#appointmentscontroller)
* [CommentsController](#commentscontroller)
* [UserMessage](#usermessage)
* [UserMessagesController](#usermessagescontroller)
* [Project](#project)
* [ProjectsHelper](#projectshelper)
* [ProjectsController](#projectscontroller)
* [Mailer](#mailer)
* [MyController](#mycontroller)
* [Attachment](#attachment)
* [AttachmentsController](#attachmentscontroller)
* [AccountController](#accountcontroller)
* [SettingsHelper](#settingshelper)
* [ApplicationController](#applicationcontroller)
* [AccountController](#accountcontroller)

# Ablaufbeschreibung init.rb
Zur Laufzeit werden die Klassen um weitere Klassen- und Instanzmethoden ergänzt, die vom Plugin *redmine\_social* benötigt werden. Koordiniert wird das über **init.rb**. Sie ist für das Plugin *redmine\_social* also essentiell. Für das Testen des Plugins wird sie bspw. über *redmine_social/test/test\_helper.rb* eingebunden.

Anhand von *User* soll der Ablauf beschrieben werden. In der *init.rb* wird die Klasse *User* zur Laufzeit via

```ruby
User.send(:include, ::RedmineSocialExtends::UserExtension)
```

erweitert. `User.send(:include, <Module>)` ist synonym zu `User.include(<Module>)`. *User* wird damit zu einem sog. **Mixin**, d. h. eine Klasse kombiniert mit einem Modul. Das Modul *UserExtension* ist in *lib/patch\_user.rb* definiert und hat folgenden Aufbau:

```ruby
module UserExtension
  module ClassMethods
    # ...
  end

  module InstanceMethods
    # ...
  end

  def self.included(receiver)
    receiver.extend  ClassMethods
    receiver.send :include, InstanceMethods
    receiver.class_eval do
      # ...
    end
  end
end
```

1. Nach dem Aufruf von `User.send :include, RedmineSocialExtends::UserExtension` wird die Methode *UserExtension#self.included(receiver)* aufgerufen. Der Methode wird hier das Klassenobjekt *User* an *receiver* übergeben.
2. Über `receiver.extend ClassMethods` werden *receiver* alle Methoden des Moduls *UserExtension::ClassMethods* als Klassenmethoden hinzugefügt.
3. Analog dazu werden über `receiver.send :include, InstanceMethods` *receiver* alle Methoden des Moduls *UserExtension::InstanceMethods* als Instanzmethoden hinzugefügt.

Danach stehen also *receiver* (hier der Klasse *User*) alle Methoden von *ClassMethods* als Klassenmethoden und alle Methoden von *InstanceMethods* als Instanzmethoden zur Verfügung. Sie können über `User.a_class_method` bzw. `my_user.a_instance_method` aufgerufen werden.

`receiver.class_eval` führt den übergebenen Code-Block zur Laufzeit zwischen

```ruby
class User
  # und
end
```

aus. Das Redmine-Social-Plugin nutzt das, um bspw. zusätzliche Action-Filter, Assoziationen und Validatoren zu ergänzen:

```ruby
# Modul UserExtension
def self.included(receiver)
  receiver.class_eval do
    validates :skill_list, length: { maximum: 20 }
    has_many :photos, :order => "created_at desc", :dependent => :destroy
  end
end

# Modul UsersController
def self.included(receiver)
  receiver.class_eval do
    before_filter :require_admin, :except => [:show, :user_search, :contact_member_search, :online_live_count, :crop_profile_photo, :upload_profile_photo]
  end
end
```

Leider werden auch über `receiver.class_eval` Methoden ergänzt, sodass nicht alle Methoden in den Modulen *ClassMethods* und *InstanceMethods* zu finden sind:

```ruby
# Modul UsersController
def self.included(receiver)
  receiver.class_eval do
    def update
      #...
    end

    def contact_member_search
      #...
    end

    def require_user_security(user_id)
      #...
    end
  end
end
```

Die instanzmethoden *update*, *contact_member_search*, *require_user_security(user_id)* sind also nicht im Modul *InstanceMethods* sondern im Codeblock für `receiver.class_eval` definiert. Auch sie können dann über bspw. `my_user.update` aufgerufen werden.

Im Folgenden werden alle Erweiterungen nach Klassen geordnet aufgelistet

---

# User

## Klassenmethoden
* **security\_hash**
* **calc\_security\_number**(sec\_hash)
* **method\_missing**(method\_name, \*args, &block)

## Instanzmethoden
* **avatar\_photo\_url**(size = :original)
* **selected\_security\_options**
* **sort**
* **can\_request\_friendship\_with**(user)
* **friendship\_exists\_with?**(friend)
* **has\_reached\_daily\_friend\_request\_limit?**
* **create\_private\_project**(user=self)

## Validatoren
* `validates :interest_list, length: { maximum: 20 }`
* `validates :skill_list, length: { maximum: 20 }`

## Assoziationen
* `has_many :photos`
* `has_many :albums`
* `belongs_to :avatar`
* `has_many :friendships`
* `has_many :accepted_friendships`
* `has_many :pending_friendships`
* `has_many :friendships_initiated_by_me`
* `has_many :friendships_not_initiated_by_me`
* `has_many :occurances_as_friend`
* `belongs_to :private_project`

---

# UsersController

## Instanzmethoden
* **upload\_profile\_photo**
* **tag\_search**
* **crop\_profile\_photo**
* **update**
* **contact\_member\_search**
* **require\_user\_security**(user\_id)

## Action-Filter
* `before_filter :require_admin, ...`
* `before_filter(:only => [:show]){ ... }`

---

# AppointmentsController

## Instanzmethoden
* **edit**

---

# CommentsController

## Instanzmethoden
* **create\_general\_comment**

## Action-Filter
* `before_filter :find_model_object`
* `before_filter :find_project_from_association`
* `before_filter :authorize`

---

# UserMessage

## Instanzmethoden
* **send\_mails**
* **get\_history**
* **generate\_sent\_receiver\_copy**(receiver\_id = self.receiver\_id, receiver\_list = nil)
* **recipients\_mail**
* **receiver\_list**

## Assoziationen
* `has_and_belongs_to_many :group_invitations`
* `belongs_to :parent`

## Action-Filter
* `after_save :send_mails`

---

# UserMessagesController

## Instanzmethoden
* private **get\_reply\_message**
* **create**
* **history\_messages**

## Action-Filter
* `before_filter :get_reply_message,  :only => [:new, :create, :show]`

---

# Project

## Assoziationen
* `has_many :albums`
* `has_one :exclusive_user`

---

# ProjectsHelper

## Instanzmethoden
* **private\_project\_settings\_tabs**(project=nil)

---

# ProjectsController

## Instanzmethoden
* private **no\_private\_project**

## Action-Filter
* `before_filter :no_private_project, :only => [:show]`

---

# Mailer

## Klassenemthoden
* **message\_id\_for**(object)

## Instanzmethoden
* **comment\_added**(comment)
* **user\_message\_sent**(user\_message)

---

# MyController

## Instanzmethoden
* **interest\_search**
* **skill\_search**
* **prepare\_tag\_params**
* **render\_block**
* **account**

---

# Attachment

## Instanzmethoden
* **sort**
* **render\_to\_image**(options=nil)
* **image\_convertable?**
* **thumbnailable?**
* **thumbnail**(options={})

---

# AttachmentsController

## Instanzmethoden
* **show**
* **thumbnail**
* **sent\_render\_to\_image**(options=nil)

---

# AccountController

## Instanzmethoden
* **set\_initial\_session\_scope**

## Action-Filter
* `after_filter :set_initial_session_scope, :only => [:login]`

---

# SettingsHelper

## Instanzmethoden
* **generate\_select\_from\_key**(key,value,name\_pre,display\_attribute="name")
* **settings\_hash\_to\_html**(settings,name\_pre="settings")

---

# ApplicationController

## Instanzmethoden
* **set\_user\_session\_scope**
* **generate\_qr\_code**(url = params[:p_url], size\_x=30, size\_y=30)

---

# AccountController

## Instanzmethoden
* **set\_initial\_session\_scope**

## Action-Filter
* `after_filter :set_initial_session_scope, :only => [:login]`
