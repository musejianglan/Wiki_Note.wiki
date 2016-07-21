### 将数据库从asserts中拷贝到应用data/data/包路径/databases/中
```
public class CopyDBHelper {

	/**
	 * @param args
	 */
	public static final String ASSETS_SRC = "db/test.db";//数据库源地址
	public static final String DB_PATH = "/data/data/包路径/databases";//数据库文件夹
	public static final String DB_SRC = "/data/data/包路径/databases/test.db";//目标存放数据库地址

	/**
	 * 异步拷贝数据库文件
	 */
	public static void copyDB(final Context context) {
		new Thread() {
			@Override
			public void run() {
				File file = new File(DB_PATH);
				if (!file.exists()) {
					file.mkdir();
				}
				File file2 = new File(DB_SRC);
				if (!file2.exists()) {
					copyAssetsToFilesystem(context, ASSETS_SRC, DB_SRC);
				}
			}
		}.start();
	}

	/**
	 * 从assets文件夹，拷贝到系统文件夹下
	 * 
	 * @param assetsSrc
	 *            起始路径
	 * @param des
	 *            目的路径
	 * @return 是否成功
	 */
	private static boolean copyAssetsToFilesystem(Context context,
			String assetsSrc, String des) {
		InputStream istream = null;
		OutputStream ostream = null;
		try {
			AssetManager am = context.getAssets();
			istream = am.open(assetsSrc);
			ostream = new FileOutputStream(des);
			byte[] buffer = new byte[1024];
			int length;
			while ((length = istream.read(buffer)) > 0) {
				ostream.write(buffer, 0, length);
			}
			istream.close();
			ostream.close();
		} catch (Exception e) {
			try {
				if (istream != null)
					istream.close();
				if (ostream != null)
					ostream.close();
			} catch (Exception ee) {
			}
			return false;
		}
		return true;
	}

}
```