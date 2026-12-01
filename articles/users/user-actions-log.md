<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Actions_Log",
    "title": "Dziennik dzia\u0142a\u0144 u\u017cytkownik\u00f3w",
    "description": " ",
    "author": ""
}
-->

## Wprowadzenie

Komponent Dziennik działań użytkowników (com_actionlogs) zapewnia
infrastrukturę do tworzenia dziennika audytu aktywności w witrynie. Działania,
które są rejestrowane, mogą być precyzyjnie dostosowywane przez administratora
witryny. Rozszerzenia firm trzecich mogą podłączać się do komponentu, aby
dodawać niestandardowe komunikaty lub umożliwiać systemowi przetwarzanie
standardowych działań administratora.

**Uwaga:** Tylko superużytkownicy mają dostęp do komponentu Dziennik działań użytkowników.

## Dziennik działań użytkowników

Aby wyświetlić listę Dziennika działań użytkowników:

- Wybierz **Użytkownicy → Dziennik działań użytkowników** z menu administratora.

![strona listy dziennika działań użytkowników](../../../pl/images/users/user-actions-log/01-user-actions-log-list.png)

Na tej stronie superużytkownik ma ogólny przegląd wszystkich działań
użytkowników wykonanych w witrynie.

- Eksportuj zaznaczone jako CSV: ten przycisk eksportuje tylko elementy zaznaczone na
  widocznej liście.
- Eksportuj wszystko jako CSV: ten przycisk eksportuje wszystkie rekordy. Filtry są
  ignorowane.
- Usuń: ten przycisk usuwa zaznaczone elementy.
- Wyczyść dziennik: ten przycisk usuwa wszystkie wpisy dziennika.
- Opcje: formularz konfiguracji umożliwiający ustawienie opcji rejestrowania.

## Opcje

Formularz Dziennik działań użytkowników: Opcje umożliwia superużytkownikowi
wybranie zdarzeń, które mają być rejestrowane, oraz określenie, czy w danych
dziennika mają być uwzględniane adresy IP.

![strona opcji dziennika działań użytkowników](../../../pl/images/users/user-actions-log/02-user-actions-log-options.png)

## Wtyczki

System rejestrowania działań korzysta z kilku wtyczek:

### Działania dziennika — Joomla

Po włączeniu ta wtyczka rejestruje podstawowe działania użytkowników, w tym
takie działania jak logowanie/wylogowanie, aktualizacja artykułu czy dodanie
modułu. Wtyczka nie ma parametrów,

### System — Dziennik działań użytkowników

Po włączeniu ta wtyczka określa liczbę dni, po których dzienniki zostaną
usunięte. Wartość zero oznacza, że dzienniki nigdy nie będą automatycznie
usuwane.

### Prywatność — Dzienniki działań

Po włączeniu ta wtyczka eksportuje dane dziennika działań na potrzeby żądania
użytkownika dotyczącego prywatności.

## Moduł najnowszych działań

Ten moduł jest wyświetlany tylko superużytkownikom na pulpicie głównym.

![moduł dziennika działań użytkowników](../../../pl/images/users/user-actions-log/03-user-actions-log-module.png)

## Jak podłączyć rozszerzenie do systemu

Zachęcamy do edytowania tej sekcji poprzez jej ulepszanie lub poprawianie.

### Skrypt instalacyjny komponentu

Dodaj rozszerzenie do tabeli (`#__action_logs_extensions`), aby pojawiło się
w konfiguracji Dziennika działań użytkowników.
```php
            $extension = 'com_mycomponent';
            $db = Factory::getDbo();
            $db->setQuery(' INSERT into #__action_logs_extensions (extension) VALUES ('.$db->Quote($extension).') ' );
            try {
                // If it fails, it will throw a RuntimeException
                $result = $db->execute();
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Dodaj konfigurację rozszerzenia do tabeli (`#__action_log_config`), aby dane
Twoich działań były przechwytywane.
```php
           $logConf = new stdClass();
            $logConf->id = 0;
            $logConf->type_title = 'transaction';
            $logConf->type_alias = $extension;
            $logConf->id_holder = 'id';
            $logConf->title_holder = 'trans_desc';
            $logConf->table_name = '#__mycomponent_transaction';
            $logConf->text_prefix = 'COM_MYCOMPONENT_TRANSACTION';

            try {
                // If it fails, it will throw a RuntimeException
                // Insert the object into the table.
                $result = Factory::getDbo()->insertObject('#__action_log_config', $logConf);
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Oczywiście najlepiej byłoby przeprowadzić sprawdzenie, aby upewnić się, że
rekord jeszcze nie istnieje.

### Pomocnik komponentu

W tym przykładzie pomocnik komponentu służy do przechowywania działań.
```php
       /**
         * Record transaction details in log record
         * @param   object  $user    Saves getting the current user again.
         * @param   int     $tran_id  The transaction id just created or updated
         * @param   int     $id  Passed id reference from the form to identify if new record
         * @return  boolean True
         */
        public static function recordActionLog($user = null, $tran_id = 0, $id = 0)
        {
                // get the component details such as the id
            $extension =  MycomponentHelper::getExtensionDetails('com_mycomponent');
            // get the transaction details for use in the log for easy reference
            $tran = MycomponentHelper::getTransaction($tran_id);
            $con_type = "transaction";
            if ($id === 0) { $type = 'New '; } else { $type = 'Update '; }

            $message = array();
            $message['action'] = $con_type;
            $message['type'] = $type . $tran->tran_type . ' - '.$tran->tran_desc . ' $' . $tran->tran_amount;
            $message['id'] = $tran->id;
            $message['title'] = $extension->name;
            $message['extension_name'] = $extension->name;
            $message['itemlink'] = "index.php?option=com_mycomponent&task=transaction.edit&id=".$tran->id;
            $message['userid'] = $user->id;
            $message['username'] = $user->username;
            $message['accountlink'] = "index.php?option=com_users&task=user.edit&id=".$user->id;

            $messages = array($message);

            $messageLanguageKey = Text::_('COM_MYCOMPONENT_TRANSACTION_LINK');
            $context = $extension->name.'.'.$con_type;

            $fmodel = MycomponentHelper::getForeignModel('Actionlog', 'ActionlogsModel');

            $fmodel->addLog($messages, $messageLanguageKey, $context, $user->id);

            return true;
        }

        /**
         * Get the Model from another component for use
         * @param   string  $name    The model name. Optional. Default to my own for safety.
         * @param   string  $prefix  The class prefix. Optional
         * @param   array   $config  Configuration array for model. Optional
         * @return object   The model
         */
        public function getForeignModel($name = 'Transaction', $prefix = 'MycomponentModel', $config = array('ignore_request' => true))
        {
            \Joomla\CMS\MVC\Model\ItemModel::addIncludePath(JPATH_ADMINISTRATOR . '/components/com_actionlogs/models', 'ActionlogsModelActionlog');
            $fmodel = \Joomla\CMS\MVC\Model\ItemModel::getInstance($name, $prefix, $config);

            return $fmodel;
        }
```

### Formularz transakcji w części frontowej

Teraz, gdy podstawy są już skonfigurowane, musimy tylko wywołać ten proces.
Przechwytujemy informacje o transakcji, która jest tworzona lub aktualizowana,
i mamy model o nazwie `transactionform.php`. To w metodzie
Save chcemy przechwycić wpis w dzienniku.
```php
       // So the code above this point checks and does what it should do and then after the successful save of the record, we check for the parameter setting to see if logging is required, we pass key elements to recordActionLog.
            $table = $this->getTable();

            if ($table->save($data) === true) {

                /* ---------------------------------------------------------------- */
                // trigger transaction log if required
                $act_log = $params->get('act_log', 0);
                if ($act_log && $table->id) {
                    // gather information and log in a new action log record
                    MycomponentHelper::recordActionLog($user, $table->id, $data['id']);
                }
                /* ---------------------------------------------------------------- */

                return $table->id;
            } else {
                return false;
            }
```

### Plik językowy

Na koniec, aby pomóc w wyświetlaniu listy Dziennika działań w panelu
administracyjnym Joomla, chcemy ustawić w pliku językowym
en-GB/com_mycomponent.ini pewne kluczowe elementy danych do wyświetlenia.
```ini
    COM_MYCOMPONENT_TRANSACTION_LINK="User {username} created a transaction ( {type} )"
```

*Przetłumaczone przez openai.com*