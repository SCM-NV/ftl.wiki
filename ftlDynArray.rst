ftlDynArray is a sequence container that encapsulates dynamic size arrays.

The storage of the dynArray is handled automatically, being expanded and
contracted as needed. dynArrays usually occupy more space than static arrays,
because more memory is allocated to handle future growth. This way a dynArray
does not need to reallocate each time an element is inserted, but only when the
additional memory is exhausted. The total amount of allocated memory can be
queried using the ``Capacity()`` function. Extra memory can be returned to the
system via a call to ``ShrinkToFit()``.

Reallocations are usually costly operations in terms of performance. The
``Reserve()`` function can be used to eliminate reallocations if the number of
elements is known beforehand.

The complexity of common operations on dynArrays is as follows:

+ Random access: constant O(1)

+ Insertion or removal of elements at the end: amortized constant O(1)

+ Insertion or removal of elements: linear in distance to the end of the
  dynArray O(n)

The Fortran array that is encapsulated by an ftlDynArray instance is available
as the ``data`` member. Note that ``data`` always has the correct size, i.e. the
number of elements currently stored, not the number of elements storable before
reallocation happens (that would be the capacity). Here is an example snippet
that prints the contents of a dynArray of type ``T``.

.. code:: fortran

   type(ftlDynArrayT) :: dArr

   ! note that size(dArr) == dArr%Size() == size(dArr%data)

   do i = 1, size(dArr)
      write (*,*) i, dArr%data(i)
   enddo

ftlDynArray basically a Fortran reimplementation of C++'s `std::vector`_. The
name was changed because `std::vector`_ is a really inappropriate name for
something that does not satisfy the mathematical definition of a vector.

.. _`std::vector`: http://en.cppreference.com/w/cpp/container/vector



=============
Instantiation
=============

Macros
******

ftlDynArray uses the following macros for instantiation:

``FTL_TEMPLATE_TYPE``
   The type of the objects to be stored in the container, e.g. ``integer(8)`` or
   ``MyDerivedType``. Do *not* add the enclosing ``type()`` for derived types.

``FTL_TEMPLATE_TYPE_IS_DERIVED``
   This needs to be defined if ``FTL_TEMPLATE_TYPE`` is a derived type.

``FTL_TEMPLATE_TYPE_MODULE``
   The name of the module in which ``FTL_TEMPLATE_TYPE`` is defined. Specifying
   this is probably only necessary if ``FTL_TEMPLATE_TYPE`` is a derived type.

``FTL_TEMPLATE_TYPE_NAME``
   A convenient user-readable name for the stored type, e.g. ``Int`` . This will
   be used in the type-name of the dynArray container itself and the module in
   which it is available, e.g. setting this to ``Int`` will result in the type
   ``ftlDynArrayInt`` available in module ``ftlDynArrayIntModule``.

``FTL_INSTANTIATE_TEMPLATE``
   If this macro is defined the template will be instantiated. If not, the
   template will not be instantiated, but some information about the ftlDynArray
   container (e.g. its name and the kind of iterator it provides) will be passed
   on to subsequent template instantiations (e.g. [[ftlAlgorithms]]).


Example instantiations
**********************

Example instantiation of a ftlDynArray for ``integer(8)``. The resulting type
``ftlDynArrayInt`` is available in ``ftlDynArrayIntModule``.

.. code:: fortran

   #define FTL_TEMPLATE_TYPE integer(8)
   #define FTL_TEMPLATE_TYPE_NAME Int
   #define FTL_INSTANTIATE_TEMPLATE
   #include "ftlDynArray.F90_template"

Example instantiation of a ftnDynArray for a derived type (``Point2D``)
defined in module ``Point2DModule``. The resulting type ``ftlDynArrayPoint2D``
is available in ``ftlDynArrayPoint2DModule``.

.. code:: fortran

   #define FTL_TEMPLATE_TYPE Point2D
   #define FTL_TEMPLATE_TYPE_IS_DERIVED
   #define FTL_TEMPLATE_TYPE_MODULE Point2DModule
   #define FTL_TEMPLATE_TYPE_NAME Point2D
   #define FTL_INSTANTIATE_TEMPLATE
   #include "ftlDynArray.F90_template"



=======
Methods
=======


Construction, destruction & assignment
**************************************


``ftlDynArray%New()``
---------------------

   Constructs a new ftlDynArray container from a variety of data sources:

   + Default constructor. Constructs an empty container.

      .. code:: fortran

         subroutine New(self)
            type(ftlDynArrayT), intent(out) :: self

      Example usage:

      .. code:: fortran

         type(ftlDynArrayInt) :: dArr
         call dArr%New() ! empty and size(dArr) == 0

   + Constructs the container with a size of n, optionally populating it with
     ``n`` copies of ``val``.

      .. code:: fortran

         subroutine New(self, n, val)
            type(ftlDynArrayT), intent(out)           :: self
            integer           , intent(in)            :: n
            T                 , intent(in) , optional :: val

      Example usage:

      .. code:: fortran

         type(ftlDynArrayInt) :: dArr
         call dArr%New(5)     ! array with 5 uninitialized integers
         call dArr%New(10, 0) ! with 10 integers of value 0

   + Copy constructor. Constructs the container with the copy of the contents of
     ``other``.

      .. code:: fortran

         subroutine New(self, n, val)
            type(ftlDynArrayT), intent(out) :: self
            type(ftlDynArrayT), intent(in)  :: other

      Example usage:

      .. code:: fortran

         type(ftlDynArrayInt) :: dArr1, dArr2
         call dArr1%New(5, 1)  ! array with 5 integers of value 1
         call dArr2%New(dArr1) ! copy of dArr2

   + Construction from a normal Fortran array.

      .. code:: fortran

         subroutine New(self, n, val)
            type(ftlDynArrayT), intent(out) :: self
            T                 , intent(in)  :: array(:)

      Example usage:

      .. code:: fortran

         type(ftlDynArrayInt) :: dArr
         call dArr%New([1,5,8,0]) ! size is now 4, values are as specified


``ftlDynArray%Delete()``
------------------------

   Destructs the container. The used storage is deallocated.

   .. code:: fortran

      subroutine Delete(self)
         type(ftlDynArrayT), intent(inout) :: self

   Example usage:

   .. code:: fortran

      type(ftlDynArrayInt) :: dArr
      call dArr%New([1,2,3,4,5,6,7,8]) ! allocates memory for 8 integers
      call dArr%Delete()               ! deallocates the allocated memory


Capacity
********


``ftlDynArray%Reserve()``
-------------------------

   Increase the capacity of the container to a value that's greater or equal to
   ``n``. If ``n`` is greater than the current capacity, new storage is allocated,
   otherwise the method does nothing. If ``n`` is greater than the current
   capacity, all iterators and pointers to elements are invalidated. Otherwise, no
   iterators or pointers are invalidated.

   .. code:: fortran

      subroutine Reserve(self, n)
         type(ftlDynArrayT), intent(inout) :: self
         integer           , intent(in)    :: n


``ftlDynArray%Capacity()``
--------------------------

   Returns the number of elements that the container has currently allocated space for.

   .. code:: fortran

      pure integer function Capacity(self)
         type(ftlDynArrayT), intent(in) :: self


Modifiers
*********


``ftlDynArray%Clear()``
-----------------------

Removes all elements from the container. Invalidates any pointers, or iterators
referring to contained elements. Any past-the-end iterators are also
invalidated.

   .. code:: fortran

      subroutine Capacity(self)
         type(ftlDynArrayT), intent(inout) :: self


``ftlDynArray%Resize()``
------------------------

   Resizes the container to contain ``n`` elements. If the current size is greater
   than ``n``, the container is reduced to its first ``n`` elements.  If the
   current size is less than ``n``, additional elements are appended and optionally
   initialized with copies of ``val``.

   .. code:: fortran

      subroutine Resize(self, n, val)
         type(ftlDynArrayT), intent(inout)        :: self
         integer           , intent(in)           :: n
         T                 , intent(in), optional :: val
