# Schéma
![](https://i.imgur.com/91FWMC4.png)

## Old
![](https://i.imgur.com/zb5UFKh.png)

# Fichier SQL généré par le schéma
```sql
CREATE TABLE "user" (
	"id" serial NOT NULL,
	"email" varchar NOT NULL UNIQUE,
	"password" integer NOT NULL,
	CONSTRAINT user_pk PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);



CREATE TABLE "file" (
	"id" serial NOT NULL,
	"id_folder_parent" integer NOT NULL,
	"content" varchar NOT NULL,
	"is_titlepage" BOOLEAN NOT NULL,
	"title" varchar NOT NULL,
	"subtitle" varchar NOT NULL,
	"school" varchar NOT NULL,
	"lang" varchar NOT NULL,
	"date" DATE NOT NULL,
	"is_toc" BOOLEAN NOT NULL,
	"is_toc_own_page" BOOLEAN NOT NULL,
	"is_links_as_notes" BOOLEAN NOT NULL,
	CONSTRAINT file_pk PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);



CREATE TABLE "folder" (
	"id" serial,
	"name" varchar NOT NULL,
	"id_folder_parent" integer,
	"id_user_owner" serial,
	CONSTRAINT folder_pk PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);



CREATE TABLE "author" (
	"id" serial NOT NULL,
	"full_name" varchar NOT NULL,
	CONSTRAINT author_pk PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);



CREATE TABLE "file_author" (
	"id_file" integer NOT NULL,
	"id_author" integer NOT NULL
) WITH (
  OIDS=FALSE
);



CREATE TABLE "wait_process" (
	"token" serial NOT NULL,
	"id_file" integer NOT NULL,
	"is_finished" integer NOT NULL,
	"error_message" varchar,
	CONSTRAINT wait_process_pk PRIMARY KEY ("token")
) WITH (
  OIDS=FALSE
);




ALTER TABLE "file" ADD CONSTRAINT "file_fk0" FOREIGN KEY ("id_folder_parent") REFERENCES "folder"("id");

ALTER TABLE "folder" ADD CONSTRAINT "folder_fk0" FOREIGN KEY ("id_folder_parent") REFERENCES "folder"("id");
ALTER TABLE "folder" ADD CONSTRAINT "folder_fk1" FOREIGN KEY ("id_user_owner") REFERENCES "user"("id");


ALTER TABLE "file_author" ADD CONSTRAINT "file_author_fk0" FOREIGN KEY ("id_file") REFERENCES "file"("id");
ALTER TABLE "file_author" ADD CONSTRAINT "file_author_fk1" FOREIGN KEY ("id_author") REFERENCES "author"("id");

ALTER TABLE "wait_process" ADD CONSTRAINT "wait_process_fk0" FOREIGN KEY ("id_file") REFERENCES "file"("id");


```