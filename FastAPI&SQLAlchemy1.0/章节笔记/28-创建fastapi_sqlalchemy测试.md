# 创建fastapi_sqlalchemy测试

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

# main.py

import uvicorn

from fastapi import FastAPI, Depends, HTTPException

from sqlalchemy.orm import Session

from datetime import date

from table_2_models import Departments, Employees

from database import SessionLocal, engine

app = FastAPI()

# 依赖项：获取数据库会话

def get_db():

db = SessionLocal()

#### try:

#### yield db

#### finally:

db.close()

# 部门相关接口

@app.post("/departments/")

def create_department(name: str, location: str, db: Session = Depends(get_db)):

db_department = Departments(name=name, location=location)

db.add(db_department)

db.commit()

db.refresh(db_department)

#### return db_department

@app.get("/departments/")

def read_departments(db: Session = Depends(get_db)):

return db.query(Departments).all()

@app.get("/departments/{department_id}")

def read_department(department_id: int, db: Session = Depends(get_db)):

department = db.query(Departments).filter(Departments.id == department_id).first()

#### if not department:

raise HTTPException(status_code=404, detail="Department not found")

#### return department

#### if __name__ == "__main__":

# 直接在代码中启动uvicorn服务器

uvicorn.run(

app="fastapi_sqlalchemy:app", # 指定要运行的FastAPI应用实例

host="0.0.0.0", # 允许外部访问（本地可通过127.0.0.1或localhost访问）

port=8000, # 端口号

reload=True # 开发模式：代码修改后自动重启（生产环境需去掉）

)

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
