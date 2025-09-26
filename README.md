from flask import Flask, render_template, redirect, url_for, request, flash, send_file
from flask_sqlalchemy import SQLAlchemy
from forms import StudentForm, SearchForm
from models import db, Student
import csv
import io
import os

app = Flask(__name__)
basedir = os.path.abspath(os.path.dirname(__file__))
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + os.path.join(basedir, 'students.db')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
app.config['SECRET_KEY'] = 'change_this_secret_key'

db.init_app(app)

# Create DB if not exists
with app.app_context():
    db.create_all()


@app.route('/', methods=['GET', 'POST'])
def index():
    form = SearchForm()
    page = request.args.get('page', 1, type=int)
    query = Student.query

    if form.validate_on_submit():
        term = form.q.data.strip()
        if term:
            query = query.filter(
                (Student.first_name.ilike(f'%{term}%')) |
                (Student.last_name.ilike(f'%{term}%')) |
                (Student.email.ilike(f'%{term}%')) |
                (Student.student_id.ilike(f'%{term}%'))
            )
        # preserve search in query string
        return redirect(url_for('index', q=term))

    # If search passed via query string
    q = request.args.get('q', '')
    if q:
        form.q.data = q
        query = query.filter(
            (Student.first_name.ilike(f'%{q}%')) |
            (Student.last_name.ilike(f'%{q}%')) |
            (Student.email.ilike(f'%{q}%')) |
            (Student.student_id.ilike(f'%{q}%'))
        )

    students = query.order_by(Student.id.desc()).paginate(page=page, per_page=8)
    return render_template('index.html', students=students, form=form)


@app.route('/student/add', methods=['GET', 'POST'])
def add_student():
    form = StudentForm()
    if form.validate_on_submit():
        s = Student(
            student_id=form.student_id.data,
            first_name=form.first_name.data,
            last_name=form.last_name.data,
            email=form.email.data,
            course=form.course.data,
            year=form.year.data,
            gpa=form.gpa.data
        )
        db.session.add(s)
        db.session.commit()
        flash('Student added successfully.', 'success')
        return redirect(url_for('index'))
    return render_template('student_form.html', form=form, title='Add Student')


@app.route('/student/<int:student_id>/edit', methods=['GET', 'POST'])
def edit_student(student_id):
    s = Student.query.get_or_404(student_id)
    form = StudentForm(obj=s)
    if form.validate_on_submit():
        form.populate_obj(s)
        db.session.commit()
        flash('Student updated.', 'success')
        return redirect(url_for('index'))
    return render_template('student_form.html', form=form, title='Edit Student')


@app.route('/student/<int:student_id>/delete', methods=['POST'])
def delete_student(student_id):
    s = Student.query.get_or_404(student_id)
    db.session.delete(s)
    db.session.commit()
    flash('Student deleted.', 'info')
    return redirect(url_for('index'))


@app.route('/student/<int:student_id>')
def student_detail(student_id):
    s = Student.query.get_or_404(student_id)
    return render_template('student_detail.html', s=s)


@app.route('/export')
def export_csv():
    students = Student.query.order_by(Student.id).all()
    output = io.StringIO()
    writer = csv.writer(output)
    writer.writerow(['ID','Student ID','First Name','Last Name','Email','Course','Year','GPA'])
    for s in students:
        writer.writerow([s.id, s.student_id, s.first_name, s.last_name, s.email, s.course, s.year, s.gpa])
    output.seek(0)
    return send_file(io.BytesIO(output.getvalue().encode('utf-8')),
                     mimetype='text/csv',
                     as_attachment=True,
                     download_name='students.csv')


if __name__ == '__main__':
    app.run(debug=True)
    # Task-1
