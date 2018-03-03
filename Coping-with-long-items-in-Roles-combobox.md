Role, used for Lambda functions has name and ARN. ARN is pretty long and look like following:
```
arn:aws:iam::01234567891:role/lambda_basic_execution
```
Together with name it make combobox items very long:
```
lambda_basic_execution (arn:aws:iam::01234567891:role/lambda_basic_execution)
```
And the JComboBox gets large width:
image

There are few options how this can be implemented more nice.
* Replace the combobox with a textbox or label with a current value and open a popup dialog to change it.
* Extend BasicComboBoxUI and customize its PopUp: [workaround in the bug](https://bugs.java.com/bugdatabase/view_bug.do?bug_id=4880218).
* Enlarge the popup size when it is invoked: [example](https://stackoverflow.com/a/956078/2897506).
* Show only short name in the combobox items and display longer text in a tooltip for individual item: [example](https://stackoverflow.com/a/7423782/2897506) 
* Something else?

An option with a dialog is most reliable, but outstanding the current approach - I would keep it as the lest preferable.

An option with extended BasicComboBoxUI did not work well in my case.

An option with the enlarged popup in some reason did not work either. I could enlarge a width of the popup, but not the width of its containing list:
```
        functionRoles.addPopupMenuListener(new PopupMenuListener() {
            @Override
            public void popupMenuWillBecomeVisible(PopupMenuEvent e) {
                JComboBox box = (JComboBox) e.getSource();
                Object comp = box.getUI().getAccessibleChild(box, 0);
                if (!(comp instanceof JPopupMenu))
                    return;
                JPopupMenu popupMenu = (JPopupMenu) comp;
                JComponent scrollPane = (JComponent) popupMenu.getComponent(0);
                Dimension size = new Dimension();
                size.width = box.getPreferredSize().width;
                size.height = scrollPane.getPreferredSize().height;
                scrollPane.setPreferredSize(size);
                //  following line for Tiger
                //  scrollPane.setMaximumSize(size);
            }

            @Override
            public void popupMenuWillBecomeInvisible(PopupMenuEvent e) {

            }

            @Override
            public void popupMenuCanceled(PopupMenuEvent e) {

            }
        });
```

An option I chose for now - displaying tooltips for individual items within the combobox and set the tooltip on the combobox itself. There is an issue, that a tooltip for an item is drawn within the popup boundaries and it is cut, when it's wider. I consider it as a reasonable solution for now.