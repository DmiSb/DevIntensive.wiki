# GreenDAO-Helper

## 1. Работа с VIEW в GreenDAO

В проекте DevIntensive, на примере которого приводится данное описание, в базе данных используются следующие таблицы: USERS (список пользователей) и USER_LIKES (список лайков пользователей).

Для ускорения доступа к именам пользователей, поставивших лайк определенному пользователю, было бы удобно воспользоваться представлением, созданным в базе данных. 

Для выполнения произвольного запроса к базе данных необходимо использовать экземпляр сессии подключения к базе данных. В рамках указанного проекта это возможно через класс DataManager:

````
DaoSession daoSession = DataManager.getInstance().getDaoSession();
````

Выполняем запрос на создание пердставления:

````
daoSession
  .getDatabase()
  .execSQL("CREATE VIEW IF NOT EXISTS V_USER_LIKES AS "+
           "SELECT USER_REMOTE_ID, USER_LIKE_BY, FULL_NAME "+
           "FROM USER_LIKES LEFT JOIN USERS ON USER_LIKE_BY = REMOTE_ID");
````
Синтаксис создания представления согласно официальной документации на SQLite:
https://www.sqlite.org/lang_createview.html

Создаваемое представление формирует список лайков пользователей с именами пользователей, которые их поставили.

Запрос необходимо выполнить до начала его использования, например, после загрузки данных с сервера и записи в базу данных.

Далее необходимо создать класс модели данного представления:

````
@Entity (active = true, createInDb = false, nameInDb = "V_USER_LIKES")
 public class LikeByUser {
 
    private String userRemoteId;

    private String userLikeBy;

    private String fullName;
}
````

Ключевым  моментом  является отключение создания  в базе данных таблицы с именем V_USER_LIKES путем установки значения поля createInDb в  false.

После автогенерации кода и "появления" класса LikeByUserDAO наша модель готова к "применению".

Получить список лайков определенного пользователя:

````
public static List<LikeByUser> getLikesByUser(String remoteId) {

        final LikeByUserDao mLikeByUserDao =  DataManager.getInstance().getDaoSession().getLikeByUserDao();

        return mLikeByUserDao
                .queryBuilder()
                .where(LikeByUserDao.Properties.UserRemoteId.eq(remoteId))
                .list();
    }
````    

## 2. Прямые запросы к таблицам

Через экземпляр подключения к базе данных возможно выполнение прямых произвольных запросов на изменение данных (вставка, редактирование, удаление). 
Это является оправданным, если необходимо выполнить операцию на нескольких строках одной таблицы одним запросом, либо в сложных запросов с вычислениями, либо одновременном изменении нескольких таблиц в рамках одной транзакции.

В качестве примера возьмем запрос изменения рейтинга пользователя таблицы USERS, используемой в рамках проекта DevIntensive.
````
// Создаем массив параметров (в нашем случае достаточно использовать тип String)
String[] params = new String[3];
// Заполняем его
params[0] = rating;
params[1] = rait;
params[2] = remoteId;
// Получаем экземпляр сессии подключения к базе данных, как в разделе выше
DaoSession daoSession = DataManager.getInstance().getDaoSession();
// Выполняем запрос
daoSession
  .getDatabase()
  .execSQL("UPDATE USERS SET RATING = ?, RAIT = ? WHERE REMOTE_ID = ?", params);
// Очищаем кэш сессии  
daoSession.clear();
````
Необходимость очистки кэша сессии обусловлена тем, что последующие запросы не будут видеть выполненное изменение.

В случае необходимости, выполнение нескольких операций в рамках одной транзакции выглядит следующим образом:
````
// Старт транзакции
daoSession.getDatabase().beginTransaction();
try {
  daoSession
    .getDatabase()
    .execSQL("UPDATE USERS SET RATING = ?, RAIT = ? WHERE REMOTE_ID = ?", params);
  
  // Последующие операции  
  daoSession
    .getDatabase()
    .execSQL(...);
  ...  
  daoSession
    .getDatabase()
    .execSQL(...);  
    
  // Установка признака успешного выполнения запросов
  daoSession.getDatabase().setTransactionSuccessful();
  // Очистка кэша сессии
  daoSession.clear();
} finally {
  // Завершение транзакции
  daoSession.getDatabase().endTransaction();
}
````
Установка признака успешного выполнения запросов необходима для корректного завершения транзакции. В ходе ее завершения в классе SQLiteSession GreenDAO выполняется проверка этого признака. Если он установлен, то выполняется Commit, в противном случае Rollback и "откат" всех изменений. 
````
if (successful) {
    listener.onCommit(); // might throw
} else {
    listener.onRollback(); // might throw
}

````
Таким образом, если какая-либо из операций не завершится должным образом и признак успешности не будет установлен, все изменения будут аннулированы за один раз.