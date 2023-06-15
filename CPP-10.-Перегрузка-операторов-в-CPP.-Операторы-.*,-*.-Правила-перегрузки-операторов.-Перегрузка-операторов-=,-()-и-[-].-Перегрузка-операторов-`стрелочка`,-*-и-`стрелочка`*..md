# **Перегрузка операторов в С++**

Шесть операторов, которые перегружать нельзя

1. `.` - доступ к члену объекта
2. `.*` - см ниже
3. `::` - доступ к контексту
4. `?` - тернарный оператор (не смогли придумать, как перегрузить)
5. `sizeof` - размер объекта
6. `typeid` - id типа объекта

Указатель на метод:

- тык
    
    ```cpp
    auto pf = &A::f();
    A obj;
    (obj.*pf)(); // .* имеет ниже приоритет чем ()
    ```
    

`->*` аналогичен `.*`, только работаем с указателем на объект.

# **Правила перегрузки операторов**

1. `=`, `()`, `[]`, `->`, `->*` перегружаются только как члены класса
2. Бинарные операторы можно перегружать или как члены класса (более предпочтительно), или как внешние функции
3. Унарные перегружаем как члены класса.
4. `&&`, `||`, `,` , `&` особенность операторов в том, что второй операнд может не вычисляться, но при перегрузке он будет вычислен обязательно

## **Перегрузка оператора `=`: копирование, перенос**
    
    ```cpp
    Array& Array::operator=(const Array& arr)
    {
      if( this == &arr ) return *this;
    	if ( this->count != arr.count) 
    	{
    	  delete []this->mas;
    	  this->count = arr.count;
    	  this->mass = new double[this->count];
    	}
    	memcpy(this->mass, arr.mass, this->count * sizeof(double)); // плохая функция, но лень цикл писать
    	return *this;
    }
     
    Array& Array::operator=(Array&& arr)
    {
      if( this == &arr ) return *this;
    	if ( this->count != arr.count) 
    	{
    	  delete []this->mas;
    	  this->count = arr.count;
    	}
    	this->mass = arr.mas;
    	arr.mas = nullptr;
    	return *this;
    }
    ```

## **Перегрузка оператора `()`**

```cpp


```

## **Перегрузка оператора `[]`**

```cpp
    double& Array::operator[](const Index& index)
    {
      if (index < 0 || index >= cnt) throw std::out_of_range("Error: class Array operator [];");
      return mas[index];
    }
```

### TODO
    
