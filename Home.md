Welcome to the Assignment-11 wiki!
a.What's the use of SQL Lite open helper class?


A helper class to manage database creation and version management.

You create a subclass implementing onCreate(SQLiteDatabase), onUpgrade(SQLiteDatabase, int, int) and optionally onOpen(SQLiteDatabase), and this class takes care of opening the database if it exists, creating it if it does not, and upgrading it as necessary. Transactions are used to make sure the database is always in a sensible state.

This class makes it easy for ContentProvider implementations to defer opening and upgrading the database until first use, to avoid blocking application startup with long-running database upgrades.

For an example, see the NotePadProvider class in the NotePad sample application, in the samples/ directory of the SDK. This class this class assumes monotonically increasing version numbers for upgrades.




b. What is the use of OnUpgrade function in SQLiteOpenHelper class?

I would like to explain with a sample code as follows--
// Creating Tables
@Override
public void onCreate(SQLiteDatabase db) {
    String CREATE_CONTACTS_TABLE = "CREATE TABLE " + TABLE_CONTACTS + "("
            + KEY_ID + " INTEGER PRIMARY KEY," + KEY_NAME + " TEXT,"
            + KEY_PH_NO + " TEXT" + ")";
    db.execSQL(CREATE_CONTACTS_TABLE);
}

// Upgrading database
@Override
public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
    // Drop older table if existed
    db.execSQL("DROP TABLE IF EXISTS " + TABLE_CONTACTS);

    // Create tables again
    onCreate(db);
}

 
onUpgrade is basically for handling new db changes(could be new columns addition,table addition) for any new version of your app.

Let's say you have an app in google play with dbversion=1 and now you are planning to relase a new version of your app with additional feature which needs database changes. 
so you change your dbversion=2 and the onUpgrade method automatically gets called for the users who are already using your old version of the app


c. How to show SQLite database table information in Android application what is the best
way to do it?
This can be best done by using a Table Layout.
Below Coe Snippet is for sample implementation of the above concept----

Using the SQLite i prepare database from that i will get row's and display using the TableLayout with TextView..

this is the database adapter class 
public class DBAdapter3x3  {

public static final String KEY_ROWID = "_id";
public static final String KEY_NAME = "name";
public static final String KEY_MOVES = "moves";
public static final String KEY_TIME = "time";
private static final String TAG = "DBAdapter";
private static final String DATABASE_NAME = "SliderDB3x3.db";
private static final String DATABASE_TABLE = "topscore3x3"; 
private static final int DATABASE_VERSION = 1;
private static final String DATABASE_CREATE = "create table topscore3x3 " +
                                        "(_id integer primary key autoincrement, "
                                        + "name text not null, moves integer not null," 
                                        + "time text not null);";

private final Context context;
private DatabaseHelper DBHelper;
private SQLiteDatabase db;

public DBAdapter3x3(Context ctx)    {
    this.context = ctx;
    DBHelper = new DatabaseHelper(context);
}

private static class DatabaseHelper extends SQLiteOpenHelper    {

    DatabaseHelper(Context context)     {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db)   {
        try  {
            db.execSQL(DATABASE_CREATE);
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion)   {
        Log.w(TAG, "Upgrading database from version " + oldVersion + " to "
                + newVersion + ", which will destroy all old data");
        db.execSQL("DROP TABLE IF EXISTS contacts");
        onCreate(db);
    }
}

//---opens the database---
public DBAdapter3x3 open() throws SQLException      {

    db = DBHelper.getWritableDatabase();
    return this;
}

//---closes the database---
public void close()   {
    DBHelper.close();
}

//---insert a contact into the database---
public long insertContact(String name, int moves,String time)   {

    ContentValues initialValues = new ContentValues();
    initialValues.put(KEY_NAME, name);
    initialValues.put(KEY_MOVES, moves);
    initialValues.put(KEY_TIME, time);
    return db.insert(DATABASE_TABLE, null, initialValues);
}

//---deletes a particular contact---
public boolean deleteContact(long rowId)    {

    return db.delete(DATABASE_TABLE, KEY_ROWID + "=" + rowId, null) > 0;
}

//---retrieves all the contacts---
public Cursor getAllContacts()  {

    return db.query(DATABASE_TABLE, new String[] {KEY_ROWID, KEY_NAME,
            KEY_MOVES, KEY_TIME}, null, null, null, null, null);
}

//---retrieves a particular contact---
public Cursor getContact(long rowId) throws SQLException    {

    Cursor mCursor = db.query(true, DATABASE_TABLE, new String[] {KEY_ROWID, KEY_NAME, 
                     KEY_MOVES, KEY_TIME}, KEY_ROWID + "=" + rowId, null,null, null, null, null);
    if (mCursor != null) {
        mCursor.moveToFirst();
    }
    return mCursor;
}

//---updates a contact---
public boolean updateContact(long rowId, String name, int moves, String time)   {

    ContentValues args = new ContentValues();
    args.put(KEY_NAME, name);
    args.put(KEY_MOVES, moves);
    args.put(KEY_TIME, time);       
    return db.update(DATABASE_TABLE, args, KEY_ROWID + "=" + rowId, null) > 0;
}
//public Cursor fetchAllNotes() {


public Cursor SortAllRows() {
    return db.query(DATABASE_TABLE, new String[] { KEY_ROWID, KEY_NAME, 
             KEY_MOVES,KEY_TIME}, null, null, null, null, KEY_MOVES + " ASC");
}
}
-----------------------------------------------
I used database in this activity 

public class TopScore3x3 extends AppCompatActivity  {

private DBAdapter3x3 db;

@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.db3x3);      

    db = new DBAdapter3x3(this);        
    getall();    
    delete();

private void delete()  {

    db.open();       
    Cursor c = db.SortAllRows();
    int i=1;
    if (c.moveToFirst())   {        
        do {            
            if(i>10) { db.deleteContact(i); } 
            i++;
        } while (c.moveToNext());
    }
    c.close();
    db.close();
}   

private void getall()  {
    //---get all contacts---
    db.open();
    //db.fetchAllNotes();
    Cursor c = db.SortAllRows();
    int i=1;
    if (c.moveToFirst())   {        
        do {
            DisplayContact(c,i++);
        } while (c.moveToNext());
    }
    c.close();
    db.close();
} 

public void DisplayContact(Cursor c,int row )   {            

     String name11 = c.getString(1) + c.getString(2) + c.getString(3);           
     tv1.setText(name11 );

  }
 } 


