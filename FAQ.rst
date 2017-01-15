+ **Will the FTL work with my compiler?**

   The FTL uses many Fortran 2003 features and hence needs a reasonably new
   compiler. Quite a sad thing to say in the year 2017, but that's the way it
   is.  It was tested with gfortran >= 4.9 and ifort >= 15.

+ **Can I put derived types with owning pointers into FTL containers?**

   No. Well, technically you can, but you would have to make sure to deallocate
   these pointers (or whatever other resource the type has acquired) manually
   before calling a method like erase or letting the container go out of scope.
   This is super inconvenient, but it will be fixed in the too distant future ...

+ **Can I use the FTL in a proprietary application?**

   Yes, absolutely! Section 3 of the `GNU Lesser General Public License`_
   permits the inclusion of material from header files into proprietary code.
   Since the entire FTL is basically a collection of header files, the entire
   library is covered under section 3. However, if you fix bugs in or otherwise
   improve the FTL, you are required to publish these changes.

.. _`GNU Lesser General Public License`: https://www.gnu.org/licenses/lgpl-3.0.txt
