# waec-gpa-converter
Python tool converting WASSCE grades to US 4.0 GPA scale for Nigerian students

"""
WAEC to US GPA Converter
Author: Uche Peace Anya
Purpose: Convert West African Senior School Certificate grades to US 4.0 GPA scale
Built for Nigerian students applying to US universities
"""

def get_grade_point(grade):
    """Convert WASSCE grade to US grade point using standard 4.0 scale"""
    grade_scale = {
        'A1': 4.0,  # Excellent
        'B2': 3.5,  # Very Good  
        'B3': 3.0,  # Good
        'C4': 2.5,  # Credit
        'C5': 2.0,  # Credit
        'C6': 1.5,  # Credit
        'D7': 1.0,  # Pass
        'E8': 0.5,  # Pass
        'F9': 0.0   # Fail
    }
    return grade_scale.get(grade.upper(), None)

def calculate_gpa():
    """Main program: Collects subjects and calculates cumulative + STEM GPA"""
    print("=== WAEC to US GPA Converter ===")
    print("Enter your WASSCE subjects and grades. Type 'done' when finished.\n")
    
    subjects = []
    total_points = 0
    stem_points = 0
    stem_subjects = 0
    
    # List of STEM subjects for separate GPA calculation
    stem_list = ['mathematics', 'physics', 'chemistry', 'biology', 
                 'further mathematics', 'agricultural science']
    
    while True:
        subject = input("Subject name (or 'done' to finish): ").strip()
        if subject.lower() == 'done':
            break
            
        if not subject:
            print("Subject cannot be empty. Try again.")
            continue
            
        grade = input(f"Grade for {subject} (A1-F9): ").strip().upper()
        grade_point = get_grade_point(grade)
        
        if grade_point is None:
            print("Invalid grade. Use A1, B2, B3, C4, C5, C6, D7, E8, or F9.")
            continue
            
        subjects.append({'subject': subject, 'grade': grade, 'points': grade_point})
        total_points += grade_point
        
        # Check if STEM subject for separate calculation
        if subject.lower() in stem_list:
            stem_points += grade_point
            stem_subjects += 1
        
        print(f"Added: {subject} - {grade} = {grade_point} points\n")
    
    if not subjects:
        print("No subjects entered. Exiting.")
        return
    
    # Calculate GPAs
    cumulative_gpa = round(total_points / len(subjects), 2)
    stem_gpa = round(stem_points / stem_subjects, 2) if stem_subjects > 0 else 0
    
    # Display formatted report
    print("\n" + "="*50)
    print("           ACADEMIC REPORT")
    print("="*50)
    print(f"{'Subject':<25} {'Grade':<8} {'Points'}")
    print("-"*50)
    
    for sub in subjects:
        print(f"{sub['subject']:<25} {sub['grade']:<8} {sub['points']}")
    
    print("-"*50)
    print(f"Total Subjects: {len(subjects)}")
    print(f"Cumulative GPA: {cumulative_gpa} / 4.0")
    if stem_subjects > 0:
        print(f"STEM GPA: {stem_gpa} / 4.0 ({stem_subjects} subjects)")
    print("="*50)
    print("\nNote: This tool uses standard US 4.0 conversion. Verify with target universities.")

if __name__ == "__main__":
    calculate_gpa()