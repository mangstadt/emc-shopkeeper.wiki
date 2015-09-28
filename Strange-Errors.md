Strange errors that have been reported.  Are they worth investigating?

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><Error><Timestamp>2015-07-13 18:44:28Z</Timestamp><Version>0.5.3</Version><DatabaseVersion>29</DatabaseVersion><JavaVersion>1.8.0_45</JavaVersion><OS>Windows 8.1</OS><Locale>en_US</Locale><WebStart>false</WebStart><StackTrace>java.lang.ArrayIndexOutOfBoundsException: Array index out of range: 62&#13;
	at java.util.Vector.get(Unknown Source)&#13;
	at java.awt.geom.Area.getCachedBounds(Unknown Source)&#13;
	at java.awt.geom.Area.getBounds2D(Unknown Source)&#13;
	at emcshop.gui.lib.InfiniteProgressPanel.paintComponent(InfiniteProgressPanel.java:258)&#13;
	at javax.swing.JComponent.paint(Unknown Source)&#13;
	at javax.swing.JComponent.paintChildren(Unknown Source)&#13;
	at javax.swing.JComponent.paint(Unknown Source)&#13;
	at javax.swing.JComponent.paintToOffscreen(Unknown Source)&#13;
	at javax.swing.RepaintManager$PaintManager.paintDoubleBuffered(Unknown Source)&#13;
	at javax.swing.RepaintManager$PaintManager.paint(Unknown Source)&#13;
	at javax.swing.RepaintManager.paint(Unknown Source)&#13;
	at javax.swing.JComponent._paintImmediately(Unknown Source)&#13;
	at javax.swing.JComponent.paintImmediately(Unknown Source)&#13;
	at javax.swing.RepaintManager$4.run(Unknown Source)&#13;
	at javax.swing.RepaintManager$4.run(Unknown Source)&#13;
	at java.security.AccessController.doPrivileged(Native Method)&#13;
	at java.security.ProtectionDomain$1.doIntersectionPrivilege(Unknown Source)&#13;
	at javax.swing.RepaintManager.paintDirtyRegions(Unknown Source)&#13;
	at javax.swing.RepaintManager.paintDirtyRegions(Unknown Source)&#13;
	at javax.swing.RepaintManager.prePaintDirtyRegions(Unknown Source)&#13;
	at javax.swing.RepaintManager.access$1300(Unknown Source)&#13;
	at javax.swing.RepaintManager$ProcessingRunnable.run(Unknown Source)&#13;
	at java.awt.event.InvocationEvent.dispatch(Unknown Source)&#13;
	at java.awt.EventQueue.dispatchEventImpl(Unknown Source)&#13;
	at java.awt.EventQueue.access$500(Unknown Source)&#13;
	at java.awt.EventQueue$3.run(Unknown Source)&#13;
	at java.awt.EventQueue$3.run(Unknown Source)&#13;
	at java.security.AccessController.doPrivileged(Native Method)&#13;
	at java.security.ProtectionDomain$1.doIntersectionPrivilege(Unknown Source)&#13;
	at java.awt.EventQueue.dispatchEvent(Unknown Source)&#13;
	at java.awt.EventDispatchThread.pumpOneEventForFilters(Unknown Source)&#13;
	at java.awt.EventDispatchThread.pumpEventsForFilter(Unknown Source)&#13;
	at java.awt.EventDispatchThread.pumpEventsForHierarchy(Unknown Source)&#13;
	at java.awt.EventDispatchThread.pumpEvents(Unknown Source)&#13;
	at java.awt.EventDispatchThread.pumpEvents(Unknown Source)&#13;
	at java.awt.EventDispatchThread.run(Unknown Source)&#13;
</StackTrace></Error>
```

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><Error><Timestamp>2015-08-07 20:08:27Z</Timestamp><Version>0.5.4</Version><DatabaseVersion>30</DatabaseVersion><JavaVersion>1.8.0_31</JavaVersion><OS>Windows 8.1</OS><Locale>en_US</Locale><WebStart>false</WebStart><StackTrace>java.lang.RuntimeException: java.sql.SQLException: An SQL data change is not permitted for a read-only connection, user or database.&#13;
	at emcshop.model.UpdateModelImpl$DownloadThread.run(UpdateModelImpl.java:308)&#13;
Caused by: java.sql.SQLException: An SQL data change is not permitted for a read-only connection, user or database.&#13;
	at org.apache.derby.impl.jdbc.SQLExceptionFactory.getSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.Util.generateCsSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.TransactionResourceImpl.wrapInSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.TransactionResourceImpl.handleException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedConnection.handleException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.ConnectionChild.handleException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedStatement.executeStatement(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedPreparedStatement.executeStatement(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedPreparedStatement.execute(Unknown Source)&#13;
	at emcshop.db.InsertStatement.execute(InsertStatement.java:213)&#13;
	at emcshop.db.DirbyDbDao.insertTransaction(DirbyDbDao.java:566)&#13;
	at emcshop.model.UpdateModelImpl$DownloadThread.run(UpdateModelImpl.java:258)&#13;
Caused by: ERROR 25502: An SQL data change is not permitted for a read-only connection, user or database.&#13;
	at org.apache.derby.iapi.error.StandardException.newException(Unknown Source)&#13;
	at org.apache.derby.iapi.error.StandardException.newException(Unknown Source)&#13;
	at org.apache.derby.impl.sql.conn.GenericAuthorizer.authorize(Unknown Source)&#13;
	at org.apache.derby.impl.sql.execute.GenericResultSetFactory.getInsertResultSet(Unknown Source)&#13;
	at org.apache.derby.exe.acf81e0010x014fx09c5x82f8xffffa80633ecf.createResultSet(Unknown Source)&#13;
	at org.apache.derby.impl.sql.execute.BaseActivation.decorateResultSet(Unknown Source)&#13;
	at org.apache.derby.impl.sql.execute.BaseActivation.execute(Unknown Source)&#13;
	at org.apache.derby.impl.sql.GenericActivationHolder.execute(Unknown Source)&#13;
	at org.apache.derby.impl.sql.GenericPreparedStatement.executeStmt(Unknown Source)&#13;
	at org.apache.derby.impl.sql.GenericPreparedStatement.execute(Unknown Source)&#13;
	... 6 more&#13;
</StackTrace></Error>
```

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><Error><Timestamp>2015-08-24 16:35:42Z</Timestamp><Version>0.5.4</Version><DatabaseVersion>null</DatabaseVersion><JavaVersion>1.8.0_45</JavaVersion><OS>Windows 8.1</OS><Locale>en_GB</Locale><WebStart>false</WebStart><StackTrace>java.sql.SQLException: Database 'db' not found.&#13;
	at org.apache.derby.impl.jdbc.SQLExceptionFactory.getSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.SQLExceptionFactory.getSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.Util.generateCsSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.Util.generateCsSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedConnection.newSQLException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedConnection.handleDBNotFound(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.EmbedConnection.&lt;init&gt;(Unknown Source)&#13;
	at org.apache.derby.jdbc.InternalDriver.getNewEmbedConnection(Unknown Source)&#13;
	at org.apache.derby.jdbc.InternalDriver.connect(Unknown Source)&#13;
	at org.apache.derby.jdbc.InternalDriver.connect(Unknown Source)&#13;
	at org.apache.derby.jdbc.AutoloadedDriver.connect(Unknown Source)&#13;
	at java.sql.DriverManager.getConnection(Unknown Source)&#13;
	at java.sql.DriverManager.getConnection(Unknown Source)&#13;
	at emcshop.db.DirbyDbDao.createConnection(DirbyDbDao.java:1664)&#13;
	at emcshop.db.DirbyDbDao.init(DirbyDbDao.java:105)&#13;
	at emcshop.db.DirbyEmbeddedDbDao.&lt;init&gt;(DirbyEmbeddedDbDao.java:29)&#13;
	at emcshop.EMCShopkeeper.launchGui(EMCShopkeeper.java:357)&#13;
	at emcshop.EMCShopkeeper.main(EMCShopkeeper.java:215)&#13;
Caused by: ERROR XJ004: Database 'db' not found.&#13;
	at org.apache.derby.iapi.error.StandardException.newException(Unknown Source)&#13;
	at org.apache.derby.impl.jdbc.SQLExceptionFactory.wrapArgsForTransportAcrossDRDA(Unknown Source)&#13;
	... 18 more&#13;
</StackTrace></Error>
```