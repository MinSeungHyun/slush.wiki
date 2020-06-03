`Slush.SingleTypeAdapter` is for RecyclerView with single view type.

## Example
```kotlin
val listEditor = Slush.SingleTypeAdapter<Book>()
    .setItemLayout(R.layout.item_book)
    .setItems(items)
    .setLayoutManager(LinearLayoutManager(this))
    .onBind { view, book ->
        view.bookName.text = book.name
    }
    .onItemClick { clickedView, position ->
        Log.d(TAG, "Clicked: $position")
    }
    .into(recyclerView)
    .itemListEditor

listEditor.addItem(Book("New Book"))
```

## Create
`Slush.SingleTypeAdapter<ITEM>()`  
`ITEM` is your item type.

## Methods

### setItemLayout(int layoutId) [Required]
Set layout file id of item.

### setLayoutManager(RecyclerView.LayoutManager layoutManager) [Required]
Set layout manager of RecyclerView.  
It is optional if layout manager is already set.

