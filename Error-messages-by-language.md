This document lists the message templates defined in `ErrorMessagesTableBuilder.cs`, grouped by `ErrorCode` and language. It reflects the source code supplied with the project; wording and punctuation are reproduced as implemented.

## How messages are generated

- `{0}` is replaced by the field name (`dataName`).
- `{1}` and `{2}` are replaced by rule parameters, such as the expected text or length limits.
- `MessageEnd` is appended after the formatted message (empty by default).
- When a message is missing for the selected language and code, `ErrorMessageMgr` returns `An error occurred, code: {0}` using the enum name instead.

## Language selection

The `Build` method currently routes these language codes:

- `en-gb`
- `en-us`
- `fr-fr`
- `es-es`
- `de-de`
- `it-it`
- `zh-cn`
- `hi-in`
- `pt-pt`
- `pt-br`
- `da-dk`
- `bn-bd`

## Message templates by language

### `en-gb`

| ErrorCode | Message template |
|---|---|
| `True` | {0} must be true |
| `False` | {0} must be false |
| `Null` | {0} must be null |
| `NotNull` | {0} is required |
| `NotNullOrEmpty` | {0} is required |
| `NotNullOrWhiteSpace` | {0} is required |
| `Letters` | {0} must contains only letter |
| `Digits` | {0} must contains only digit |
| `LettersDigitsUnderscore` | {0} must contains only letter, digit or underscore |
| `StartsWith` | {0} must starts with: {1} |
| `EndsWith` | {0} must ends with: {1} |
| `Contains` | {0} must contain: {1} |
| `NotContains` | {0} must not contain: {1} |
| `FirstCharIn` | {0} first char must be in: {1} |
| `FirstCharNotIn` | {0} first char must be not in: {1} |
| `FirstCharLetter` | {0} first char must be a letter |
| `BetweenLength` | {0} must be between {1} and {2} characters long |
| `MinLength` | {0} must be at least {1} characters long |
| `MaxLength` | {0} must be no more than {1} characters long |
| `ExactLength` | {0} must be exactly {1} characters long |
| `Email` | {0} must be a valid email address |
| `Bool` | {0} must be a boolean |
| `Int` | {0} must be an integer |
| `Uint` | {0} must be an unsigned integer |
| `Number` | {0} must be a number |
| `String` | {0} must be a string |
| `EqualsString` | {0} must be equal to: {1} |
| `EqualsDate` | {0} must be equal to the specified date: {1} |
| `FormatDate` | {0} must be a valid date |
| `BankIban` | {0} must be a valid IBAN |
| `BankCardNumber` | {0} must be a valid Card Number |

### `en-us`

| ErrorCode | Message template |
|---|---|
| `True` | {0} must be true |
| `False` | {0} must be false |
| `Null` | {0} must be null |
| `NotNull` | {0} is required |
| `NotNullOrEmpty` | {0} is required |
| `NotNullOrWhiteSpace` | {0} is required |
| `Letters` | {0} must contain only letters |
| `Digits` | {0} must contain only digits |
| `LettersDigitsUnderscore` | {0} must contain only letters, digits, or underscores |
| `StartsWith` | {0} must start with: {1} |
| `EndsWith` | {0} must end with: {1} |
| `Contains` | {0} must contain: {1} |
| `NotContains` | {0} must not contain: {1} |
| `FirstCharIn` | {0}'s first character must be one of: {1} |
| `FirstCharNotIn` | {0}'s first character must not be one of: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} must be between {1} and {2} characters long |
| `MinLength` | {0} must be at least {1} characters long |
| `MaxLength` | {0} must be no more than {1} characters long |
| `ExactLength` | {0} must be exactly {1} characters long |
| `Email` | {0} must be a valid email address |
| `Bool` | {0} must be a Boolean value |
| `Int` | {0} must be an integer |
| `Uint` | {0} must be an unsigned integer |
| `Number` | {0} must be a number |
| `String` | {0} must be a string |
| `EqualsString` | {0} must be equal to: {1} |
| `EqualsDate` | {0} must be equal to the specified date: {1} |
| `FormatDate` | {0} must be a valid date |
| `BankIban` | {0} must be a valid IBAN |
| `BankCardNumber` | {0} must be a valid card number |

### `fr-fr`

| ErrorCode | Message template |
|---|---|
| `True` | {0} doit être vrai |
| `False` | {0} doit être faux |
| `Null` | {0} doit être null |
| `NotNull` | {0} est requis |
| `NotNullOrEmpty` | {0} est requis |
| `NotNullOrWhiteSpace` | {0} est requis |
| `Letters` | {0} doit contenir seulement des lettres |
| `Digits` | {0} doit contenir seulement des chiffres |
| `LettersDigitsUnderscore` | {0} doit contenir seulement des lettres, chiffres ou le caractère underscore |
| `StartsWith` | {0} doit commencer par: {1} |
| `EndsWith` | {0} doit se terminer par: {1} |
| `Contains` | {0} doit contenir: {1} |
| `NotContains` | {0} ne doit pas contenir: {1} |
| `FirstCharIn` | {0} doit avoir en premier un de ces caractère(s): {1} |
| `FirstCharNotIn` | {0} ne doit pas avoir en premier un de ces caractère(s): {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} doit contenir entre {1} et {2} caractères |
| `MinLength` | {0} doit contenir au moins {1} caractères |
| `MaxLength` | {0} doit contenir au maximum {1} caractères |
| `ExactLength` | {0} doit contenir exactement {1} caractères |
| `Email` | {0} doit être une adresse email valide |
| `Bool` | {0} doit être une valeur booléenne |
| `Int` | {0} doit être un entier |
| `Uint` | {0} doit être un entier non signé |
| `Number` | {0} doit être un nombre |
| `String` | {0} doit être une chaîne de caractères |
| `EqualsString` | {0} doit être égal à : {1} |
| `EqualsDate` | {0} doit être égal à la date spécifiée : {1} |
| `FormatDate` | {0} doit être une date valide |
| `BankIban` | {0} doit être un IBAN valide |
| `BankCardNumber` | {0} doit être un numéro de carte valide |

### `es-es`

| ErrorCode | Message template |
|---|---|
| `True` | *Not defined — default error message is used* |
| `False` | *Not defined — default error message is used* |
| `Null` | {0} debe ser nulo |
| `NotNull` | {0} es obligatorio |
| `NotNullOrEmpty` | {0} es obligatorio |
| `NotNullOrWhiteSpace` | {0} es obligatorio |
| `Letters` | {0} debe contener solo letras |
| `Digits` | {0} debe contener solo dígitos |
| `LettersDigitsUnderscore` | {0} debe contener solo letras, dígitos o el carácter carácter de subrayado (guion bajo) |
| `StartsWith` | {0} debe comenzar por: {1} |
| `EndsWith` | {0} debe terminar en: {1} |
| `Contains` | {0} debe contener: {1} |
| `NotContains` | {0} no debe contener: {1} |
| `FirstCharIn` | {0} debe tener como primer carácter uno de los siguientes: {1} |
| `FirstCharNotIn` | {0} no debe tener como primer carácter uno de los siguientes: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} debe tener entre {1} y {2} caracteres |
| `MinLength` | {0} debe tener al menos {1} caracteres |
| `MaxLength` | {0} no debe tener más de {1} caracteres |
| `ExactLength` | {0} debe tener exactamente {1} caracteres |
| `Email` | {0} debe ser una dirección de correo electrónico válida |
| `Bool` | {0} debe ser un valor booleano |
| `Int` | {0} debe ser un número entero |
| `Uint` | {0} debe ser un número entero sin signo |
| `Number` | {0} debe ser un número |
| `String` | {0} debe ser una cadena de texto |
| `EqualsString` | {0} debe ser igual a: {1} |
| `EqualsDate` | {0} debe ser igual a la fecha especificada: {1} |
| `FormatDate` | {0} debe ser una fecha válida |
| `BankIban` | {0} debe ser un IBAN válido |
| `BankCardNumber` | {0} debe ser un número de tarjeta válido |

### `de-de`

| ErrorCode | Message template |
|---|---|
| `True` | {0} muss wahr sein |
| `False` | {0} muss falsch sein |
| `Null` | {0} muss null sein |
| `NotNull` | {0} ist erforderlich |
| `NotNullOrEmpty` | {0} ist erforderlich |
| `NotNullOrWhiteSpace` | {0} ist erforderlich |
| `Letters` | {0} darf nur Buchstaben enthalten |
| `Digits` | {0} darf nur Ziffern enthalten |
| `LettersDigitsUnderscore` | {0} darf nur Buchstaben, Ziffern oder Unterstriche enthalten |
| `StartsWith` | {0} muss mit folgendem beginnen: {1} |
| `EndsWith` | {0} muss mit folgendem enden: {1} |
| `Contains` | {0} muss Folgendes enthalten: {1} |
| `NotContains` | {0} darf Folgendes nicht enthalten: {1} |
| `FirstCharIn` | {0}: das erste Zeichen muss eines der folgenden sein: {1} |
| `FirstCharNotIn` | {0}: das erste Zeichen darf nicht eines der folgenden sein: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} muss zwischen {1} und {2} Zeichen lang sein |
| `MinLength` | {0} muss mindestens {1} Zeichen lang sein |
| `MaxLength` | {0} darf höchstens {1} Zeichen lang sein |
| `ExactLength` | {0} muss genau {1} Zeichen lang sein |
| `Email` | {0} muss eine gültige E-Mail-Adresse sein |
| `Bool` | {0} muss ein boolescher Wert sein |
| `Int` | {0} muss eine ganze Zahl sein |
| `Uint` | {0} muss eine vorzeichenlose ganze Zahl sein |
| `Number` | {0} muss eine Zahl sein |
| `String` | {0} muss eine Zeichenkette sein |
| `EqualsString` | {0} muss gleich sein mit: {1} |
| `EqualsDate` | {0} muss gleich dem angegebenen Datum sein: {1} |
| `FormatDate` | {0} muss ein gültiges Datum sein |
| `BankIban` | {0} muss eine gültige IBAN sein |
| `BankCardNumber` | {0} muss eine gültige Kartennummer sein |

### `it-it`

| ErrorCode | Message template |
|---|---|
| `True` | {0} deve essere true |
| `False` | {0} deve essere false |
| `Null` | {0} deve essere null |
| `NotNull` | {0} è obbligatorio |
| `NotNullOrEmpty` | {0} è obbligatorio |
| `NotNullOrWhiteSpace` | {0} è obbligatorio |
| `Letters` | {0} deve contenere solo lettere |
| `Digits` | {0} deve contenere solo cifre |
| `LettersDigitsUnderscore` | {0} deve contenere solo lettere, cifre o il carattere underscore |
| `StartsWith` | {0} deve iniziare con: {1} |
| `EndsWith` | {0} deve terminare con: {1} |
| `Contains` | {0} deve contenere: {1} |
| `NotContains` | {0} non deve contenere: {1} |
| `FirstCharIn` | {0}: il primo carattere deve essere uno dei seguenti: {1} |
| `FirstCharNotIn` | {0}: il primo carattere non deve essere uno dei seguenti: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} deve avere una lunghezza compresa tra {1} e {2} caratteri |
| `MinLength` | {0} deve avere almeno {1} caratteri |
| `MaxLength` | {0} non deve avere più di {1} caratteri |
| `ExactLength` | {0} deve avere esattamente {1} caratteri |
| `Email` | {0} deve essere un indirizzo email valido |
| `Bool` | {0} deve essere un valore booleano |
| `Int` | {0} deve essere un numero intero |
| `Uint` | {0} deve essere un numero intero senza segno |
| `Number` | {0} deve essere un numero |
| `String` | {0} deve essere una stringa |
| `EqualsString` | {0} deve essere uguale a: {1} |
| `EqualsDate` | {0} deve essere uguale alla data specificata: {1} |
| `FormatDate` | {0} deve essere una data valida |
| `BankIban` | {0} deve essere un IBAN valido |
| `BankCardNumber` | {0} deve essere un numero di carta valido |

### `zh-cn`

| ErrorCode | Message template |
|---|---|
| `True` | {0} 必须为 true |
| `False` | {0} 必须为 false |
| `Null` | {0} 必须为 null |
| `NotNull` | {0} 为必填项 |
| `NotNullOrEmpty` | {0} 为必填项 |
| `NotNullOrWhiteSpace` | {0} 为必填项 |
| `Letters` | {0} 只能包含字母 |
| `Digits` | {0} 只能包含数字 |
| `LettersDigitsUnderscore` | {0} 只能包含字母、数字或下划线 |
| `StartsWith` | {0} 必须以以下内容开头：{1} |
| `EndsWith` | {0} 必须以以下内容结尾：{1} |
| `Contains` | {0} 必须包含：{1} |
| `NotContains` | {0} 不能包含：{1} |
| `FirstCharIn` | {0} 的第一个字符必须是以下字符之一：{1} |
| `FirstCharNotIn` | {0} 的第一个字符不能是以下字符之一：{1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} 的长度必须介于 {1} 和 {2} 个字符之间 |
| `MinLength` | {0} 的长度至少为 {1} 个字符 |
| `MaxLength` | {0} 的长度不能超过 {1} 个字符 |
| `ExactLength` | {0} 的长度必须正好为 {1} 个字符 |
| `Email` | {0} 必须是有效的电子邮件地址 |
| `Bool` | {0} 必须是布尔值 |
| `Int` | {0} 必须是整数 |
| `Uint` | {0} 必须是无符号整数 |
| `Number` | {0} 必须是数字 |
| `String` | {0} 必须是字符串 |
| `EqualsString` | {0} 必须等于：{1} |
| `EqualsDate` | {0} 必须等于指定日期：{1} |
| `FormatDate` | {0} 必须是有效的日期 |
| `BankIban` | {0} 必须是有效的 IBAN |
| `BankCardNumber` | {0} 必须是有效的银行卡号 |

### `hi-in`

| ErrorCode | Message template |
|---|---|
| `True` | *Not defined — default error message is used* |
| `False` | *Not defined — default error message is used* |
| `Null` | {0} का मान null होना चाहिए |
| `NotNull` | {0} आवश्यक है |
| `NotNullOrEmpty` | {0} आवश्यक है |
| `NotNullOrWhiteSpace` | {0} आवश्यक है |
| `Letters` | {0} में केवल अक्षर होने चाहिए |
| `Digits` | {0} में केवल अंक होने चाहिए |
| `LettersDigitsUnderscore` | {0} में केवल अक्षर, अंक या अंडरस्कोर होना चाहिए |
| `StartsWith` | {0} की शुरुआत इनसे होनी चाहिए: {1} |
| `EndsWith` | {0} का अंत इनसे होना चाहिए: {1} |
| `Contains` | {0} में यह शामिल होना चाहिए: {1} |
| `NotContains` | {0} में यह शामिल नहीं होना चाहिए: {1} |
| `FirstCharIn` | {0} का पहला अक्षर इनमें से एक होना चाहिए: {1} |
| `FirstCharNotIn` | {0} का पहला अक्षर इनमें से कोई नहीं होना चाहिए: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} की लंबाई {1} और {2} अक्षरों के बीच होनी चाहिए |
| `MinLength` | {0} की लंबाई कम से कम {1} अक्षर होनी चाहिए |
| `MaxLength` | {0} की लंबाई अधिकतम {1} अक्षर होनी चाहिए |
| `ExactLength` | {0} की लंबाई ठीक {1} अक्षर होनी चाहिए |
| `Email` | {0} एक मान्य ई-मेल पता होना चाहिए |
| `Bool` | {0} एक बूलियन मान होना चाहिए |
| `Int` | {0} एक पूर्णांक होना चाहिए |
| `Uint` | {0} एक हस्ताक्षरित पूर्णांक होना चाहिए |
| `Number` | {0} एक संख्या होनी चाहिए |
| `String` | {0} एक स्ट्रिंग होनी चाहिए |
| `EqualsString` | {0} इसके बराबर होना चाहिए: {1} |
| `EqualsDate` | {0} निर्दिष्ट दिनांक के बराबर होना चाहिए: {1} |
| `FormatDate` | {0} एक मान्य दिनांक होनी चाहिए |
| `BankIban` | {0} एक मान्य IBAN होना चाहिए |
| `BankCardNumber` | {0} एक मान्य कार्ड नंबर होना चाहिए |

### `pt-pt`

| ErrorCode | Message template |
|---|---|
| `True` | {0} deve ser verdadeiro |
| `False` | {0} deve ser falso |
| `Null` | {0} deve ser nulo |
| `NotNull` | {0} é obrigatório |
| `NotNullOrEmpty` | {0} é obrigatório |
| `NotNullOrWhiteSpace` | {0} é obrigatório |
| `Letters` | {0} deve conter apenas letras |
| `Digits` | {0} deve conter apenas algarismos |
| `LettersDigitsUnderscore` | {0} deve conter apenas letras, algarismos ou o carácter de sublinhado |
| `StartsWith` | {0} deve começar por: {1} |
| `EndsWith` | {0} deve terminar por: {1} |
| `Contains` | {0} deve conter: {1} |
| `NotContains` | {0} não deve conter: {1} |
| `FirstCharIn` | {0} deve ter como primeiro carácter um dos seguintes: {1} |
| `FirstCharNotIn` | {0} não deve ter como primeiro carácter um dos seguintes: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} deve ter entre {1} e {2} caracteres |
| `MinLength` | {0} deve ter pelo menos {1} caracteres |
| `MaxLength` | {0} não deve ter mais de {1} caracteres |
| `ExactLength` | {0} deve ter exactamente {1} caracteres |
| `Email` | {0} deve ser um endereço de e-mail válido |
| `Bool` | {0} deve ser um valor booleano |
| `Int` | {0} deve ser um número inteiro |
| `Uint` | {0} deve ser um número inteiro sem sinal |
| `Number` | {0} deve ser um número |
| `String` | {0} deve ser uma cadeia de caracteres |
| `EqualsString` | {0} deve ser igual a: {1} |
| `EqualsDate` | {0} deve ser igual à data especificada: {1} |
| `FormatDate` | {0} deve ser uma data válida |
| `BankIban` | {0} deve ser um IBAN válido |
| `BankCardNumber` | {0} deve ser um número de cartão válido |

### `pt-br`

| ErrorCode | Message template |
|---|---|
| `True` | {0} deve ser verdadeiro |
| `False` | {0} deve ser falso |
| `Null` | {0} deve ser nulo |
| `NotNull` | {0} é obrigatório |
| `NotNullOrEmpty` | {0} é obrigatório |
| `NotNullOrWhiteSpace` | {0} é obrigatório |
| `Letters` | {0} deve conter apenas letras |
| `Digits` | {0} deve conter apenas dígitos |
| `LettersDigitsUnderscore` | {0} deve conter apenas letras, dígitos ou sublinhado |
| `StartsWith` | {0} deve começar com: {1} |
| `EndsWith` | {0} deve terminar com: {1} |
| `Contains` | {0} deve conter: {1} |
| `NotContains` | {0} não deve conter: {1} |
| `FirstCharIn` | {0} deve ter como primeiro caractere um dos seguintes: {1} |
| `FirstCharNotIn` | {0} não deve ter como primeiro caractere um dos seguintes: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} deve ter entre {1} e {2} caracteres |
| `MinLength` | {0} deve ter pelo menos {1} caracteres |
| `MaxLength` | {0} não deve ter mais de {1} caracteres |
| `ExactLength` | {0} deve ter exatamente {1} caracteres |
| `Email` | {0} deve ser um endereço de e-mail válido |
| `Bool` | {0} deve ser um valor booleano |
| `Int` | {0} deve ser um número inteiro |
| `Uint` | {0} deve ser um número inteiro sem sinal |
| `Number` | {0} deve ser um número |
| `String` | {0} deve ser uma string |
| `EqualsString` | {0} deve ser igual a: {1} |
| `EqualsDate` | {0} deve ser igual à data especificada: {1} |
| `FormatDate` | {0} deve ser uma data válida |
| `BankIban` | {0} deve ser um IBAN válido |
| `BankCardNumber` | {0} deve ser um número de cartão válido |

### `da-dk`

| ErrorCode | Message template |
|---|---|
| `True` | {0} skal være sand |
| `False` | {0} skal være falsk |
| `Null` | {0} skal være null |
| `NotNull` | {0} er påkrævet |
| `NotNullOrEmpty` | {0} er påkrævet |
| `NotNullOrWhiteSpace` | {0} er påkrævet |
| `Letters` | {0} må kun indeholde bogstaver |
| `Digits` | {0} må kun indeholde cifre |
| `LettersDigitsUnderscore` | {0} må kun indeholde bogstaver, cifre eller understreg |
| `StartsWith` | {0} skal starte med: {1} |
| `EndsWith` | {0} skal slutte med: {1} |
| `Contains` | {0} skal indeholde: {1} |
| `NotContains` | {0} må ikke indeholde: {1} |
| `FirstCharIn` | {0} skal have som første tegn et af følgende: {1} |
| `FirstCharNotIn` | {0} må ikke have som første tegn et af følgende: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} skal have mellem {1} og {2} tegn |
| `MinLength` | {0} skal have mindst {1} tegn |
| `MaxLength` | {0} må ikke have mere end {1} tegn |
| `ExactLength` | {0} skal have præcis {1} tegn |
| `Email` | {0} skal være en gyldig e-mailadresse |
| `Bool` | {0} skal være en boolesk værdi |
| `Int` | {0} skal være et heltal |
| `Uint` | {0} skal være et usigneret heltal |
| `Number` | {0} skal være et tal |
| `String` | {0} skal være en tekststreng |
| `EqualsString` | {0} skal være lig med: {1} |
| `EqualsDate` | {0} skal være lig med den angivne dato: {1} |
| `FormatDate` | {0} skal være en gyldig dato |
| `BankIban` | {0} skal være en gyldig IBAN |
| `BankCardNumber` | {0} skal være et gyldigt kortnummer |

### `bn-bd`

| ErrorCode | Message template |
|---|---|
| `True` | {0} সত্য হতে হবে |
| `False` | {0} মিথ্যা হতে হবে |
| `Null` | {0} শূন্য হতে হবে |
| `NotNull` | {0} প্রয়োজনীয় |
| `NotNullOrEmpty` | {0} প্রয়োজনীয় |
| `NotNullOrWhiteSpace` | {0} প্রয়োজনীয় |
| `Letters` | {0} শুধুমাত্র অক্ষর রয়েছে থাকতে হবে |
| `Digits` | {0} শুধুমাত্র সংখ্যা থাকতে হবে |
| `LettersDigitsUnderscore` | {0} শুধুমাত্র অক্ষর, সংখ্যা বা আন্ডারস্কোর থাকতে হবে |
| `StartsWith` | {0} এর সাথে শুরু হতে হবে: {1} |
| `EndsWith` | {0} এর সাথে শেষ হতে হবে: {1} |
| `Contains` | {0} এ থাকতে হবে: {1} |
| `NotContains` | {0} এ থাকা উচিত নয়: {1} |
| `FirstCharIn` | {0} এর প্রথম অক্ষর এই একটি হতে হবে: {1} |
| `FirstCharNotIn` | {0} এর প্রথম অক্ষর এই একটি নয় হতে হবে: {1} |
| `FirstCharLetter` | *Not defined — default error message is used* |
| `BetweenLength` | {0} এর দৈর্ঘ্য {1} এবং {2} অক্ষরের মধ্যে হতে হবে |
| `MinLength` | {0} এর দৈর্ঘ্য কমপক্ষে {1} অক্ষর হতে হবে |
| `MaxLength` | {0} এর দৈর্ঘ্য {1} অক্ষরের বেশি হতে পারে না |
| `ExactLength` | {0} এর দৈর্ঘ্য ঠিক {1} অক্ষর হতে হবে |
| `Email` | {0} একটি বৈধ ইমেল ঠিকানা হতে হবে |
| `Bool` | {0} একটি বুলিয়ান হতে হবে |
| `Int` | {0} একটি পূর্ণসংখ্যা হতে হবে |
| `Uint` | {0} একটি স্বাক্ষরিত পূর্ণসংখ্যা হতে হবে |
| `Number` | {0} একটি সংখ্যা হতে হবে |
| `String` | {0} একটি স্ট্রিং হতে হবে |
| `EqualsString` | {0} এর সমান হতে হবে: {1} |
| `EqualsDate` | {0} নির্দিষ্ট তারিখের সমান হতে হবে: {1} |
| `FormatDate` | {0} একটি বৈধ তারিখ হতে হবে |
| `BankIban` | {0} একটি বৈধ IBAN হতে হবে |
| `BankCardNumber` | {0} একটি বৈধ কার্ড নম্বর হতে হবে |

### Dutch table present in source but not routed (`nl`)

The following table exists in the source as `Build_nl()`, but cannot currently be selected through the public language-selection path. It is listed here for completeness.

| ErrorCode | Message template |
|---|---|
| `True` | {0} moet waar zijn |
| `False` | {0} moet onwaar zijn |
| `Null` | {0} moet nul zijn |
| `NotNull` | {0} is verplicht |
| `NotNullOrEmpty` | {0} is verplicht |
| `NotNullOrWhiteSpace` | {0} is verplicht |
| `Letters` | {0} moet alleen letters bevatten |
| `Digits` | {0} moet alleen cijfers bevatten |
| `LettersDigitsUnderscore` | {0} mag alleen letters, cijfers of onderstrepingsteken bevatten |
| `StartsWith` | {0} moet beginnen met: {1} |
| `EndsWith` | {0} moet eindigen met: {1} |
| `Contains` | {0} moet bevatten: {1} |
| `NotContains` | {0} mag niet bevatten: {1} |
| `FirstCharIn` | {0} eerste teken moet een van deze zijn: {1} |
| `FirstCharNotIn` | {0} eerste teken mag niet een van deze zijn: {1} |
| `FirstCharLetter` | *Not defined* |
| `BetweenLength` | {0} lengte moet tussen {1} en {2} tekens zijn |
| `MinLength` | {0} moet minimaal {1} tekens lang zijn |
| `MaxLength` | {0} mag niet langer zijn dan {1} tekens |
| `ExactLength` | {0} moet exact {1} tekens lang zijn |
| `Email` | {0} moet een geldig e-mailadres zijn |
| `Bool` | {0} moet een booleaan zijn |
| `Int` | {0} moet een geheel getal zijn |
| `Uint` | {0} moet een geheel getal zonder teken zijn |
| `Number` | {0} moet een getal zijn |
| `String` | {0} moet een tekenreeks zijn |
| `EqualsString` | {0} moet gelijk zijn aan: {1} |
| `EqualsDate` | {0} moet gelijk zijn aan de opgegeven datum: {1} |
| `FormatDate` | {0} moet een geldige datum zijn |
| `BankIban` | {0} moet een geldige IBAN zijn |
| `BankCardNumber` | {0} moet een geldig kaartnummer zijn |

## Example

For the French `MinLength` message:

```csharp
V.Setlanguage("fr-fr");
string error = V.MinLength("Password", "abc", 8);
```

The template is `{0} doit contenir au moins {1} caractères`. With these arguments, the resulting message is:

```text
Password doit contenir au moins 8 caractères
```

## Related source files

- `ErrorCode.cs` — list of validation error codes.
- `ErrorMessagesTableBuilder.cs` — language tables and message templates.
- `ErrorMsg/ErrorMessageMgr.cs` — message lookup, parameter formatting, and fallback behaviour.
