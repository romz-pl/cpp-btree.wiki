## Biased insertion and deletion

The insertion and deletion routines have special support to avoid unnecessary rebalancing of perfectly full trees.  

* **Biased insertion**: special-case code ensures that when keys are inserted in ascending or descending order, the resulting tree will be completely full. 

* **Biased deletion**: special-case code avoids rebalancing when removing the first or last element.

