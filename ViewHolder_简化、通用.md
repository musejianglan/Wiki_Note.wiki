#### 通用ViewHolder
```
public class ViewHolder {
    public static <T extends View> T get(View convertView, int resId) {
        SparseArray<View> viewHolder = (SparseArray<View>) view.getTag();
        if (viewHolder == null) {
            viewHolder = new SparseArray<View>();
            convertView.setTag(viewHolder);
        }
        View childView = viewHolder.get(resId);
        if (childView == null) {
            childView = convertView.findViewById(resId);
            viewHolder.put(resId, childView);
        }
        return (T) childView;
    }
}
```
#### Adapter中使用
```
TextView textView = ViewHolder.get(convertView , R.id.textView);
textView.setText("");
```
