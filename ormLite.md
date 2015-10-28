事务
                SQLiteDatabase db = DBHelper.getHelper(context)
				.getReadableDatabase();
		db.beginTransaction();
		try {
			//sql语句操作
			db.setTransactionSuccessful();
		} catch (SQLException e) {
			throw e;
		}  finally {
			db.endTransaction(); // 结束事务
		}


                dao.callBatchTasks(new Callable<Void>() {
				@Override
				public Void call() throws Exception {
					
					return null;
				}
		});
querybuilder().selectColumns("id").where()//结果只包含该字段