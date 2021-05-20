## BST  
### Static analysis  
`data Expr = IntConst Int  
           | Add Expr Expr  
           | Sub Expr Expr  

eval (IntConst i) = I  
eval (Add a b) = eval a + eval b  
eval (Sub a b) = eval a - eval b  `

##