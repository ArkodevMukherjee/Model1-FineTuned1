from transformer import pipeline


model = pipeline("text-classification",model="ArkodevMukherjee/Model1")
model("This is the huggingface")