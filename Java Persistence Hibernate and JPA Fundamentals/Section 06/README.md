# Section 06: Fetching Strategies, Bytecode Enhancement and Equality.

Fetching Strategies, Bytecode Enhancement and Equality.

# What I Learned.

# SQL Joins (optional).

<div align="center"/>
	<img src="SQL_Joins.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. The **Inner Join** and **Left Outer Join** is the most common join!
2. There is also, some matching data in both columns!

<div align="center"/>
	<img src="Inner_Join_In_Action.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. **Inner Join** return matching data!

<div align="center"/>
	<img src="Left_Join_In_Action.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. The Left Join container data from left table and matching data form the right table! 

<div align="center"/>
	<img src="Lazy_Fetching.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. We are using `.find(...)` for **EntityManager**!
	- For the `.get(...)` for **Sessions**!

<div align="center"/>
	<img src="Our_Current_Entity_Setup.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. Bidirectional relationship!


# Lazy Fetching.

<div align="center"/>
	<img src="Default_Lazy.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>


<div align="center"/>
	<img src="Quiz_When_Loading.PNG"  alt="Hibernate Java Persistence!" width="600"/>
</div>

1. **Question:**
	- Wh it load **Guide** object only, or will it load its associated **Student** objects as well?



# Lab Exercise - Lazy Fetching.

# @OrderBy.

# Bytecode Enhancement (Lazy Fetching Basic Attributes).

# Equals and HashCode.

# Lab Exercise - Equals and HashCode.


