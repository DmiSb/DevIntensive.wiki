# GreenDAO: шаг за шагом

## Подключение

Добавляем плагин в build.gradle проекта в раздел зависимостей
```
dependencies {
    	...
	compile 'org.greenrobot:greendao:3.2.0'
}
```
В build.gradle модуля приложения добавляем библиотеку 
```
apply plugin: 'com.android.application'
...
apply plugin: 'org.greenrobot.greendao'
...
 
dependencies {
    	...
	compile 'org.greenrobot:greendao:3.2.0'
}
```
и добавляем настройки схемы
```
greendao {
    schemaVersion 1
    targetGenDir 'src/main/java'
}
```
В итоге наши gradle файлы могут выглядеть примерно так
```
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:2.2.3'
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
        classpath 'org.greenrobot:greendao-gradle-plugin:3.2.0'
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        jcenter()
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```
и
```
apply plugin: 'com.android.application'
apply plugin: 'android-apt'
apply plugin: 'org.greenrobot.greendao'

android {
    compileSdkVersion 25
    buildToolsVersion "25.0.2"

    defaultConfig {
        applicationId "com.softdesign.devintensive"
        minSdkVersion 15
        targetSdkVersion 25
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

greendao {
    schemaVersion 1
    targetGenDir 'src/main/java'
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    
    compile 'com.android.support:appcompat-v7:25.1.0'
    compile 'com.android.support:design:25.1.0'
    compile 'com.android.support:support-v4:25.1.0'
    
    compile 'org.greenrobot:greendao:3.2.0'
}
```
## Создание объектов БД

После синхронизации можно приступать к созданию объектов (таблиц) нашей базы данных. 

Классы объектов базы данных должны быть помечены аннотацией _@Entity_
```
@Entity(active = true, nameInDb = "USERS")
public class User {
    @Id
    private Long id;
    @NotNull
    @Unique
    private String remoteId;
    private String photo;
    private String avatar;
    @NotNull
    @Unique
    private String fullName;
    @NotNull
    @Unique
    private String searchName;
    private int rait;
    private int codeLines;
    private int projects;
    private int rating;
    private String self;
    @ToMany(joinProperties = {
            @JoinProperty(name = "remoteId", referencedName = "userRemoteId")
    })
    private List<Repository> repositories;
}
```
В аннотации _@Entity_ параметр _active_ говорит о необходимости подключиться к созданной таблице при старте приложения.
Параметр _nameInDb_ хранит имя таблицы в базе данных. Все параметры перечисляются через запятую.

Дополнительно для таблицы могут быть определены индексы, например:
```
active = true, nameInDb = "USERS",
indexes = {
    @Index(value = "fullName DESC", unique = true)
},
```

Для полей таблицы используются следующие аннотации:

_@Id_ - поле является уникальным идентификатором и имеет первичный ключ. 

Так же может использоваться параметр автоматического увеличения значения поля
```
@Id(autoincrement = true)
```
Тип поля при этом должен быть Long, так как предварительно происходит проверка значения поля на null.
 
_@NotNull_ - значение поля не может быть пустым

_@Unique_ - значение поля должно быть уникальным

_@Index(unique = true)_ - по полю должен быть создан индекс

 _@ToMany_ - определяет связь таблицы по типу один - ко многим c описанием связи, где в данном случае: 
* name = "remoteId" - имя колонки для связи текущей таблицы, 
* referencedName = "userRemoteId" - имя колонки связываемой таблицы

После выполнения всех настроек можно делать сборку проекта (пункт меню _Build - Rebuild Project_)

После успешной сборки наши объекты готовы к работе

P.S. Сборку проекта необходимо проводить после любых изменений в структуре объектов БД

## Работа с объектами БД

В классе приложения можно завести статическое поле 
```
private static DaoSession sDaoSession;
```
и в методе _onCreate()_ провести инициализацию и получить сессию подключения к базе данных
```
DaoMaster.DevOpenHelper helper = new DaoMaster.DevOpenHelper(this, "devintensive-db");
Database db = helper.getWritableDb();
sDaoSession = new DaoMaster(db).newSession();
```
Для доступа к экземпляру сессии можно создать статический метод
```
public static DaoSession getDaoSession() {
    return sDaoSession;
}
```